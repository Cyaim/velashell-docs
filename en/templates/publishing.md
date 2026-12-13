# Building, Packaging, Signing and Publishing

> See also: [Development Guide](dev-guide.md) · [CLI Manual](../cli/cli.md) · [SDK Reference](../sdk/sdk-reference.md)
> Plugin marketplace: <https://market.easilynet.top>

This page covers the road from "it runs on my machine" to "other people can install it".
Three things: **produce a correct package**, **sign it under a stable identity**, and
**get it to users**.

---

## 1. Decide these before you publish

### 1.1 The plugin id is immutable

Once published, never change `id` in `plugin.json`. It is simultaneously:

- the prefix of every command id (`acme.snippets.run`);
- the namespace of the plugin's private storage and secrets (changing it makes user data vanish);
- the key for upgrades (same id overwrites).

Convention: `<publisher>.<name>`, charset `[a-z0-9.-]`, must start and end with a letter or
digit, ≤64 characters.

### 1.2 Version and the three compatibility gates

| Field | Judged by | Consequence of getting it wrong |
| --- | --- | --- |
| `version` | semver, `1.2.0` / `1.2.0-beta.1` | The marketplace and upgrade logic order by it |
| `apiLevel` | Higher than the host supports → refused | Only bump on **breaking** changes; normally stays `1` |
| `minHostVersion` | Older host → Incompatible | Use the first compatible host release that provides a newer host API the plugin uses; never put an Avalonia version or `minSdkVersion` here |
| `minSdkVersion` | Host's bundled SDK older → Incompatible | **Required for plugins that use newer SDK surface** |

`apiLevel` is too coarse: it only covers breaking changes, and added interface methods or DTO
fields are not breaking. A plugin that uses `IRemoteTunnelApi` (SDK 1.2), `ITerminalViewApi`
(1.3) or workspace variants (1.3.1) without declaring `minSdkVersion` will install and activate
on an older host and then throw `MissingMethodException` on the first call. Declared, the old
host marks it Incompatible **during discovery** and says exactly what to upgrade.

> Host-side toolchain surface (such as `HostRegistry` in SDK 1.4) needs no declaration —
> plugin code never calls it.

`vela-plugin doctor` checks all three gates against the host on your machine.

### 1.3 Host mode

- `inProcess` (default): a collectible ALC inside the host process. Panels dock as main-window
  tabs, and the `Protocols` / `Workspaces` / `RemoteTunnel` / `Network` / `TerminalView` capabilities are
  available.
- `isolated`: its own `VelaShell.PluginHost` process; crashes and hangs cannot take the host
  down. Panels are standalone card windows.

Changing `hostMode` after publishing is a **behavioural change**: treat it as a minor version
bump and say so in the release notes.

---

## 2. Release build

```bash
dotnet build -c Release
```

A plugin project references exactly one package, `VelaShell.PluginSdk.Build`, which brings:

- `EnableDynamicLoading=true` → generates `deps.json` (how the ALC resolves the plugin's own
  dependencies) and copies dependencies to the output;
- `plugin.json` copied into the output directory (the host discovers plugins by that file);
- **shared assemblies excluded**: `VelaShell.PluginSdk.dll` and `Avalonia*.dll` never enter the
  output or `.vpx` — the loader forces them to fall back to the host's copies (types must be
  identical across ALCs), so shipping them only bloats the package;
- for plugin **direct references** to `Avalonia` / `Avalonia.AvaloniaEdit`, a check that resolved
  package versions match `VelaAvaloniaVersion` / `VelaAvaloniaEditVersion`;
- post-build manifest validation with the same rules the host applies.

`.Build` and the SDK do not depend on or transmit Avalonia. A plugin using AXAML/UI must read the exact
versions from the target host's `VelaShell/src/Directory.Packages.props`, set the corresponding properties,
and add explicit `PackageReference ... ExcludeAssets="runtime"` items; direct references provide the
AXAML/compiler build and compile assets. If those packages are not used, declare no such properties. A package
whose name starts with `Avalonia` but is not provided by the host is still treated as shared by the loader and
cannot bypass that rule by being bundled.

Native dependencies (P/Invoke `.so` / `.dylib` / `.dll`) resolve through the RID assets in
`deps.json`; ship one package per target platform, or include every RID's native assets.

---

## 3. Packing `.vpx`

```bash
dotnet build -c Release -t:PackVpx
# → bin/vpx/acme.snippets-0.1.0.vpx

vela-plugin pack bin/Release/net11.0 -o dist/
```

`.vpx` is a dedicated container, not a renamed zip:

```text
┌ 64-byte header ──────────────────────────────────────────┐
│ magic 56 50 58 1A · format version · flags · payload len │
│ payload SHA-256 · mask nonce · header CRC32              │
└──────────────────────────────────────────────────────────┘
  masked zip payload
  optional: trailing signature block (JSON: alg / publicKey / signature)
```

The signature covers those 64 bytes, and the header contains the payload length and digest —
equivalent to signing the whole package.

The package should contain: the entry DLL, `deps.json`, the plugin's own third-party
dependencies, `plugin.json` and resources. It should **not** contain
`VelaShell.PluginSdk.dll`, `Avalonia*.dll`, or any key or credential.

### 3.1 Plugin icon (optional)

Put an `icon.png` in the package root and the host's Plugin Manager window and the marketplace list and detail
pages will show it; without one they show the first letter of the display name. No manifest field is needed.

- **File name**: `icon.png`, all lowercase, in the package root (case-sensitive; `Icon.png` is not recognized).
- **Format**: PNG, **square**, 64-1024 pixels per side, at most **256 KB** (where the host and the marketplace
  differ, the stricter limit applies).
- **Getting it into the package**: keep the file in the project root and add this to the `.csproj` so the build
  copies it to the output root:

  ```xml
  <ItemGroup>
    <None Include="icon.png" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
  ```

- **If it does not qualify**: packing, upload and publishing are unaffected; the icon is simply not shown and the
  first letter is used as before. The marketplace records an `ICON_IGNORED` notice in the scan report, and the
  pre-upload check mentions it too.
- **Ship your own background**: neither the host nor the marketplace puts a backdrop behind the icon, so a
  transparent pure-white or pure-black icon can be hard to see on a light or dark theme.
- **The icon follows the latest published version**: if a new version has no `icon.png`, the marketplace stops
  showing one; already-published older versions are not back-filled, a new version is needed.

---

## 4. Signing

### 4.1 Create a key (once)

```bash
vela-plugin keygen -o ~/keys/acme.pem
```

ECDSA P-256 + SHA-256 (not Ed25519: it is not in the BCL, and the contract assembly is not
allowed to take heavyweight third-party dependencies).

> **The private key is your publisher identity.** Back it up offline, never commit it. Losing it
> means a new key, and a new key means every existing user is asked to confirm trust again.

### 4.2 Sign and verify

```bash
dotnet build -c Release -t:PackVpx -p:VelaSigningKey=$HOME/keys/acme.pem
vela-plugin sign   dist/acme.snippets-0.1.0.vpx -k ~/keys/acme.pem
vela-plugin verify dist/acme.snippets-0.1.0.vpx -k "MFkwEw..."
```

### 4.3 What users see

| Package state | Install experience |
| --- | --- |
| Valid signature, key already trusted here | Installs directly |
| Valid signature, publisher not trusted | Shows the **public-key fingerprint** and asks the user to verify it through your official channel, then "trust publisher and install" |
| Unsigned | Yellow warning ("plugins can execute code with your account permissions; install only if you trust the source"), explicit confirmation required |
| Broken signature / tampered content | **Always refused**, with no override |

After a successful install the host records a **protected installation receipt** (content hash
with integrity protection). If the plugin's files change afterwards, it is marked Invalid at
startup and the user is told to reinstall — this defends against post-install tampering.

So: **sign your packages and publish your fingerprint** (README, marketplace page, website).
The fingerprint is the only thing users can verify, and upgrade continuity depends on it.

---

## 5. Publishing to the marketplace

The VelaShell plugin marketplace is at <https://market.easilynet.top>.

Once listed, users have two ways to install your plugin:

```bash
vela-plugin install <your plugin id>       # command line, since SDK 1.5.0
```

Or download the `.vpx` from the marketplace page and pick it in **Plugin manager → Install .vpx…**.
Both land in the same directory. The single difference: the manager also records a **protected
installation receipt** for post-install tamper detection, which the CLI cannot produce (the key
lives inside the host process) - in exchange the CLI verifies the file digest, the container
digest, the signature, manifest consistency and host compatibility before writing anything.
See the [CLI manual](../cli/cli.md#2-installing-from-the-marketplace).

> The exact submission form/API belongs to the site; the list below is the material you need
> regardless of its shape.

### 5.1 Submission checklist

| Material | Source | Notes |
| --- | --- | --- |
| The `.vpx` package | `dotnet build -c Release -t:PackVpx` | Must be a **signed** Release build |
| id / version / display name | `plugin.json` | Must match the manifest inside the package exactly |
| Publisher and author | `plugin.json` `publisher` / `author` | The manager page shows `author`, falling back to `publisher` |
| Public-key fingerprint | output of `keygen` / `sign` | The users' only identity proof; **do not change it after the first submission** |
| Description and screenshots | yours | One sentence on the problem it solves, at least one screenshot |
| Compatibility | `apiLevel` / `minHostVersion` / `minSdkVersion` | Lets the marketplace tell users whether their VelaShell can install it |
| Release notes | yours | One paragraph per version; always mention new capabilities or behaviour changes |
| License and source URL | `plugin.json` `license` / `homepage` | Strongly recommended for open-source plugins |

Before submitting:

```bash
vela-plugin doctor
vela-plugin verify dist/xxx.vpx
vela-plugin info   dist/xxx.vpx
```

### 5.2 Cadence and updates

- **Same-id upgrade** replaces the directory and keeps plugin data (KV / secrets / time series).
  Migrate your own data structures — only uninstall clears data.
- **Always use the same private key for the same id**, or users face the trust prompt again.
- **Downgrade**: users can install an older `.vpx`; make sure the older version tolerates data
  written by the newer one (rebuild what it cannot read).
- **Withdrawal**: withdraw the affected version from the marketplace's "My plugins" page or with
  `vela-plugin withdraw <id>@<version> --yes` (requires an API key with `withdraw` permission), then
  ship a fix quickly. The host has **no** remote revocation mechanism, so versions already on user
  machines do not disappear — which is exactly why compatibility and safety belong before the
  release, not after.

### 5.3 Producing packages in CI (GitHub Actions)

```yaml
name: release-plugin
on:
  push:
    tags: ['v*']

jobs:
  pack:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '11.0.x' }

      - name: Restore signing key
        run: |
          install -m 600 /dev/null "$RUNNER_TEMP/key.pem"
          printf '%s' "${{ secrets.VELA_PLUGIN_KEY }}" > "$RUNNER_TEMP/key.pem"

      - name: Pack
        run: dotnet build -c Release -t:PackVpx -p:VelaSigningKey="$RUNNER_TEMP/key.pem"

      - name: Verify
        run: |
          dotnet tool install -g VelaShell.Plugin.Cli
          vela-plugin verify bin/vpx/*.vpx -k "${{ vars.VELA_PLUGIN_PUBKEY }}"

      - uses: actions/upload-artifact@v4
        with:
          name: vpx
          path: bin/vpx/*.vpx
```

### 5.4 Publishing to the marketplace straight from CI (trusted publishing)

If you don't want to upload by hand on every release, let GitHub Actions push the `.vpx` to the
marketplace directly. This uses **trusted publishing** (the same mechanism as PyPI's Trusted Publishing):
CI holds **no marketplace secret at all**. It asks GitHub for an OIDC token that is valid only for this run
and expires within minutes, and the marketplace checks that the repository, workflow and environment in
that token match what you registered. The package then goes through quarantine, signature checks, content
checks and the virus scan exactly like a manual upload: trusted publishing only relaxes *who may hand the
package in* and exempts it from no check, so a package with a file the marketplace rejects (an `.exe`, say)
is rejected via CI just the same.

**One-time setup:**

1. **Upload the first version by hand.** Trusted publishing only publishes new versions of an existing plugin;
   it never claims a new id — who owns a plugin id must be decided by a signed-in person.
2. On the marketplace's "My plugins" page, click **Trusted publishing** for the plugin and register:
   - **GitHub repository**: `owner/repo`. The marketplace looks up the repository's numeric id on GitHub and
     matches on that id from then on — renaming the repository is fine, while someone recreating a deleted
     repository under the same name will not match. Private repositories can only be registered if the
     marketplace is configured with a GitHub token.
   - **Workflow file**: the file name under `.github/workflows/`, e.g. `release.yml` (case-sensitive).
   - **Environment** (optional, **strongly recommended**): e.g. `market`. Without it, anyone with write access
     to the repository can publish by pushing a branch that edits this workflow. With it, go to the repository's
     Settings → Environments and add required reviewers, or allow only release tags to deploy to it —
     the rule must match your tag format: `[0-9]*.[0-9]*.[0-9]*` for tags like `1.2.3`, `v*` only for `v1.2.3`.
     A wrong rule raises no error; it just blocks every release at the environment.

   If one repository publishes several plugins, tick the others under "Also register for".

**Add a job to the workflow** (after the `pack` job from 5.3):

```yaml
  publish-market:
    needs: pack
    runs-on: ubuntu-latest
    environment: market          # must match the registered environment; drop it if you registered none
    permissions:
      id-token: write            # required to request the OIDC token
      contents: read
    steps:
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '11.0.x' }

      - uses: actions/download-artifact@v4
        with: { name: vpx, path: dist }

      - name: Publish to VelaShell market
        shell: bash
        run: |
          dotnet tool install -g VelaShell.Plugin.Cli
          for vpx in dist/*.vpx; do
            vela-plugin push "$vpx" --trusted --skip-duplicate
          done
```

Without installing the CLI, you can also request the OIDC token and upload directly with `curl`:

```yaml
      - name: Publish to VelaShell market (curl)
        shell: bash
        run: |
          for vpx in dist/*.vpx; do
            token=$(curl -sSf -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
              "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=velashell-market" | jq -r .value)
            status=$(curl -sS -o resp.json -w '%{http_code}' -H "Authorization: Bearer $token" \
              -F "file=@$vpx" -F "releaseNotes=Release notes (Markdown, optional)" \
              https://market.easilynet.top/api/uploads/trusted)
            case "$status" in
              202) echo "$vpx is in quarantine; it publishes automatically once the checks pass" ;;
              409) echo "$vpx: this version is already published, skipping" ;;
              *)   cat resp.json; exit 1 ;;
            esac
          done
```

| Status | Meaning |
| --- | --- |
| `202` | In quarantine; published automatically once the checks pass. See the result under "My uploads" |
| `409` | This version is already published. This is what a rerun of the same tag gets; treat it as success |
| `403` | No trusted publisher matches the token: check the repository, the workflow file name (case-sensitive) and the environment |
| `404` | The plugin does not exist on the marketplace yet: upload the first version by hand |
| `401` | Invalid token — usually the `audience` is not `velashell-market`, or the job lacks `id-token: write` |

The authoritative `audience` is the one shown in the marketplace's "Trusted publishing" drawer (a self-hosted
marketplace may have changed it). The first-party plugin repository velashell-plugins uses exactly this; see
the `publish-market` job in its `.github/workflows/release.yml`.

### 5.5 Publishing with API keys (any CI, scripts)

When you run outside GitHub Actions (GitLab CI, Jenkins, local scripts), or when automation also
needs to inspect scan status (`status`) or withdraw published versions (`withdraw`), use
marketplace **API keys**.

| Aspect | Trusted publishing (5.4) | API keys (5.5) |
| --- | --- | --- |
| Stored secret required | No (short-lived OIDC token) | Yes (protected CI secret / env var) |
| Capabilities | Upload new versions only | Chosen combination of `read` / `push` / `withdraw` |
| Supported platforms | GitHub Actions | Any CI, local script, or automation tool |
| First version | Manual upload after signing in | Manual upload after signing in (cannot claim new ids) |

**Creating an API key on the marketplace:**

1. Upload the plugin's first version manually after signing in (API keys can only publish new
   versions of existing plugins you own; they never claim a new id).
2. Open **My plugins → API keys** (available when the marketplace enables `ApiKeys:Enabled=true`)
   and create a key:
   - **Scope**: pick specific plugin ids (e.g. `acme.snippets`) or a publisher prefix (`acme.*`)
     rather than `*` whenever possible. Scope only narrows access within plugins you own.
   - **Permissions**: regular CI jobs only need `push` (which implies `read` for `--wait`). Avoid
     granting `withdraw` unless strictly needed, as it physically deletes published packages.
   - **Lifetime**: required (default 90 days, max 365 days; no non-expiring keys). Rotate by
     creating a new key and revoking the old one.
3. The plaintext key (`vela_…`) is **shown only once**. Store it immediately in the
   `VELA_PLUGIN_API_KEY` secret/environment variable, and keep it separate from your package signing
   private key (`.pem`).

Packages pushed with an API key go through the exact same quarantine, static inspection, ClamAV,
and manual-review pipeline as manual uploads.

**Example 1: GitHub Actions with `VELA_PLUGIN_API_KEY`**

```yaml
  publish-market:
    needs: pack
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '11.0.x' }

      - uses: actions/download-artifact@v4
        with: { name: vpx, path: dist }

      - name: Publish with API key
        shell: bash
        env:
          VELA_PLUGIN_API_KEY: ${{ secrets.VELA_PLUGIN_API_KEY }}
        run: |
          dotnet tool install -g VelaShell.Plugin.Cli
          for vpx in dist/*.vpx; do
            vela-plugin push "$vpx" --skip-duplicate --wait
          done
```

**Example 2: Generic shell (GitLab CI / Jenkins / local script)**

```bash
export VELA_PLUGIN_API_KEY="vela_…"
dotnet tool install -g VelaShell.Plugin.Cli

set +e
vela-plugin push dist/acme.snippets-1.2.0.vpx --skip-duplicate --wait --json > result.json
rc=$?
set -e

case "$rc" in
  0) echo "Published (or skipped duplicate)" ;;
  2) echo "Waiting for review or still scanning; check with vela-plugin status acme.snippets@1.2.0" ;;
  *) cat result.json; exit 1 ;;
esac
```

**Example 3: Calling `/api/publish/*` directly with `curl` (no CLI)**

```bash
curl -sS --fail-with-body \
  -H "Authorization: Bearer $VELA_PLUGIN_API_KEY" \
  -F "file=@dist/acme.snippets-1.2.0.vpx" \
  -F "releaseNotes=Bug fixes" \
  https://market.example.com/api/publish/uploads

curl -sS --fail-with-body \
  -H "Authorization: Bearer $VELA_PLUGIN_API_KEY" \
  https://market.example.com/api/publish/plugins/acme.snippets/versions/1.2.0
```

**State and CLI exit-code mapping:**

| `state` | `final` | Meaning | CLI exit code |
| --- | --- | --- | --- |
| `pending` | `false` | Queued or scanning in quarantine (including `--wait` timeout) | `2` |
| `needs_review` | `false` | Flagged with warnings, awaiting manual moderator review (`--wait` exits immediately) | `2` |
| `published` | `true` | Passed inspection and published | `0` |
| `rejected` | `true` | Rejected by inspection or moderation (inspect `findings`) | `1` |
| `errored` | `true` | Scanner engine error; safe to re-push the same package later | `1` |
| `withdrawn` | `true` | Withdrawn from the marketplace | `1` |

**If a key leaks:**

1. Immediately **revoke** the key under **My plugins → API keys** (revocation takes effect on the
   very next request and cannot be undone).
2. Inspect the key's **Last used** timestamp, source address, and User-Agent to see whether it was
   used unexpectedly.
3. Find every version uploaded with `publishedVia = apikey:<keyId>` (in "My uploads" or via
   `vela-plugin status <id>`) and withdraw any affected versions.

### 5.6 Letting scripts or AI agents manage your plugins

When wiring up scripts or AI agents to check scan progress or release packages, follow least
privilege and structured output:

- **Minimal scope and permissions**: grant `read` only for status checks; grant `push` only when
  releasing; never grant `withdraw` unless automated withdrawal is explicitly required. Narrow the
  scope to specific plugin ids or a publisher prefix.
- **Pass credentials only via environment variables**: provide `VELA_PLUGIN_API_KEY` through the
  environment; never embed keys in repository files, prompts, or logs.
- **Always rely on `--json` and exit codes** instead of scraping human-readable output. Typical
  workflow:
  1. Run `vela-plugin status --json` to confirm the key is valid and scoped as expected.
  2. Run `vela-plugin push <pkg.vpx> --skip-duplicate --wait --json` to upload and wait for checks.
  3. Exit code `2` (`needs_review` or `pending`) means waiting on human review or ongoing checks —
     **do not retry pushing in a loop**; report the status to a human or re-check later with
     `vela-plugin status <id>@<version> --json`.
  4. On exit code `1`, inspect `findings` when `state == "rejected"`; when `state == "errored"`,
     retrying the same package later is safe.
- **`withdraw` is irreversible**: the command requires an explicit `--yes` and never prompts
  interactively; run it only after confirming the exact `<id>@<version>`.
- For direct HTTP integration without the CLI, see the full endpoint and error-code contract in
  the marketplace repository's [docs/api.md](https://github.com/VelaShell/velashell-markets/blob/main/docs/api.md).

---

## 6. Pre-release checklist

- [ ] `id` unchanged, `version` bumped
- [ ] `apiLevel` / `minHostVersion` / `minSdkVersion` match the APIs actually used
- [ ] `displayName` / `description` / `author` / `license` / `homepage` filled in
- [ ] Release build, `vela-plugin doctor` reports no blocking problem
- [ ] No `VelaShell.PluginSdk.dll` / `Avalonia*.dll` / keys / credentials in the package
- [ ] Signed, and `vela-plugin verify -k <public key>` passes
- [ ] Installed once on a clean machine or clean data root and the main flow works
      (`vela-plugin dev run --data-root ~/.velashell-clean` builds such an environment quickly)
- [ ] Release notes describe new capabilities and behaviour changes
