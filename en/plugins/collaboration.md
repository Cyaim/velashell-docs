# Collaboration: chat bridge and outbound MCP server

> Owner: the AI assistant plugin (`plugins/VelaShell.Plugin.Ai`, id `velashell.ai`, shipped with the app).
> Click the cable icon at the top right of the AI chat panel, or search for **Collaboration** in the command palette.

This page covers the two routes that let VelaShell's agent work **alongside people and other agents**.
They point in opposite directions but share one security model (allowlists, modes, approvals), which is
why they are configured on the same page:

| Direction | Who uses it | Shape |
| --- | --- | --- |
| **Outbound** | your teammates | They @ the bot in Feishu / DingTalk / Telegram / WeCom; the agent works on an SSH session you already have open and posts the answer back to the chat |
| **Inbound** | other agents | Claude Code / Codex and friends call VelaShell as an MCP server, using the AI plugin's own toolset |

**Know the boundary first**: the bridge runs **inside the VelaShell process on your machine**.
Close VelaShell and the bot goes offline (turn on Settings → General → "minimise to tray on close"
to keep it resident). This is not a service you deploy on a server.

---

## 1. The chat bridge

### 1.1 Four channels, four inbound transports

| Channel | Inbound | Needs a public address | Can edit a sent message |
| --- | --- | --- | --- |
| Feishu / Lark | official long connection (WebSocket) | No | Yes (streams into one message) |
| DingTalk | Stream mode (WebSocket) | No | No |
| Telegram | Bot API long polling | No | Yes |
| WeCom | public callback (local HTTP listener) | **Yes** | No |

The first three **dial out from your machine**, so they work behind NAT with no networking setup.
WeCom only supports "the platform POSTs to an address you configure", which is why it is the one
channel that needs extra plumbing.

> **Feishu connection limits**: at most 50 long connections per app, and when one app runs several
> clients the platform delivers in **cluster** mode — one client picked at random, not a broadcast.
> **Do not run the same app credentials on two machines at once**; messages will land on the other
> one at random, which looks like "it sometimes doesn't answer".

### 1.2 Setting it up

**① Get the credentials** (each platform wants an app created in its own developer console):

| Channel | What to fill in | Where it comes from |
| --- | --- | --- |
| Feishu / Lark | App ID, App Secret | Open Platform → Credentials & Basic Info |
| DingTalk | Client ID (AppKey), Client Secret | Developer console → app credentials |
| Telegram | Bot Token | BotFather |
| WeCom | CorpID, AgentID, Secret, callback Token, EncodingAESKey | WeCom admin console → custom app |

Feishu needs two more things in its console, or **correct credentials still receive nothing**:
switch event subscription to the **long connection** mode and subscribe `im.message.receive_v1`,
then **publish a new version** of the app. These two are the most common way a Feishu setup fails.

**② Fill them in and press [Test].** The probe is read-only (exchange a token, read the bot's own
info, ask for the long-connection endpoint) — it sends no messages and changes no configuration.
It tells you separately whether the credentials are wrong, or the credentials are fine but the
endpoint was refused (which almost always means one of the two steps above is missing).

**③ Add the bot to a group**:

- **Feishu**: in the client, group settings → group bots → add bot, and search for your app name.
  (Feishu has **no** "scan to add the bot to a group" link — `applink`'s `client/app/open` opens a
  gadget page, and a pure bot app has none, so scanning it shows "page not available".)
- **Telegram**: once the test passes the settings page shows a QR code; scanning it jumps straight
  to the "add this bot to which group" picker.
- **DingTalk / WeCom**: follow each console's instructions to make the app visible to the target
  group or department.

**④ Authorise that chat.** While the allowlist is empty the bot **ignores everyone** — that is the
safe default: a bot that can run commands on production should not start obeying just because
someone dragged it into a group. Two ways, neither of which involves copying chat ids by hand:

- **Pairing code**: press "Generate" on the settings page and send `/pair 428913` in the chat you
  want to authorise. One use, ten minutes, five wrong tries and it dies.
- **One-click allow**: chats that tried to talk to the bot show up under "Chats that tried to talk
  to the bot", one row each with an "Allow" button.

> A pairing code **only adds a chat to the allowlist**. It cannot change the mode or the approval
> setting — it decides "may this chat talk to the bot", not "may it touch servers".

> **Your own direct message to the bot needs authorising too.** The bot cannot tell whether the
> person messaging it is you — anyone in the same tenant can message it. Serving direct messages by
> default would mean the whole company can drive your production machines.
>
> Also, "Enable the chat bridge" at the top of the page is a **master switch**, not a way to grant
> access to other people: unticked, no connection is made at all, nothing is listening on the Feishu
> side, and whatever you send in a direct message never arrives. It has to be on even for solo use.

**⑤ Bind a server**: send `/sessions` in the chat to see what is connected, then
`/use user@host:port`. The binding stores `user@host:port` rather than a session id, so it survives
a reconnect and still works after VelaShell is restarted the next day.

> **The machine does not have to be connected already** (from SDK 2.0.2). The agent has three
> session tools: `list_saved_sessions` to see what the session tree holds, `open_session` to connect
> one of those saved configurations, and `close_session` to close what it opened. So the bot can
> connect by itself even if whoever was on duty closed that tab last night.
>
> This route is tightly gated: `open_session` is a **write** operation (available only in Agent
> mode), it goes through the bridge's own approval, and **the host asks the user to confirm as
> well** — the reason the model gave appears verbatim in both prompts, so a mismatch is a red flag.
> Credentials never pass through the plugin, and a plugin can only open **saved configurations**;
> it cannot dial an arbitrary host and port.

### 1.3 What you can do from the chat

@ the bot in a group (in a direct message just talk). Slash commands:

| Command | What it does |
| --- | --- |
| `/help` | List these commands |
| `/sessions` | List the currently connected servers |
| `/use <user@host:port>` | Bind this chat to one of them |
| `/mode chat\|plan\|agent` | Change the mode (by default only downwards, see below) |
| `/new` | Drop the context and start a fresh conversation |
| `/stop` | Stop the turn that is running |
| `/status` | Show what this chat is set to |
| `/pair <code>` | Authorise this chat (available while unauthorised) |

### 1.4 Security model

These are deliberate, not accidents of the default values:

- **An empty allowlist means nobody is served.** The first time it is @-ed the bot replies once
  (and only once) with the chat id — silence would be "safer" but leaves the user stuck on step one,
  because the chat id is nowhere to be found in the Feishu or DingTalk UI.
- **The default mode is Plan (read-only)**, one notch more conservative than the chat panel.
  Someone is sitting in front of the panel and can stop it with a click; the person asking from a
  chat app may be on a train.
- **`/mode` can only lower the privilege by default.** Otherwise anyone on the allowlist could turn
  a read-only bridge into one that runs commands with a single message, and the "read-only" on the
  settings page would mean nothing. To open it, tick "Allow /mode to raise the mode from chat".
- **Approvals are text replies** (`y` allow / `n` refuse / `a` always allow in this conversation),
  and a timeout counts as **refused**. Interactive cards were not used because each platform's card
  callback has its own problems (Feishu's `card.action.trigger` is not reliably delivered over the
  long connection); text is the one channel that is solid on all four.
- **Approvers can be configured separately from "who may talk"**: anyone on duty may ask, but
  restarting a service needs the person in charge to say yes.
- **Approvals of external MCP tools follow the round that started them** (that chat's approval callback and mode, since 2026-10-25):
  with several chats running at once each asks for itself — an approval card never lands in another group, and another chat being on
  "auto approve all" no longer skips the question.
- **Stopping or denying withdraws queued transfers**: after `/stop`, a round time-out, or any denial in the round (answering `n`, Deny in the
  desktop host's confirmation, a cancelled root authentication), uploads / downloads of that round still waiting for desktop confirmation are
  withdrawn too (ending Cancelled, nothing written); approved ones finish as usual, and a round that ends normally withdraws nothing.
- **Truncated answers are still sent**: an answer with text that was cut by the output limit or a content filter, or ended by a model refusal,
  is sent as usual with a note appended, with no error and no relay switch; when the tools have all run and the model still says nothing after
  being asked to continue, the bot replies with an explanation, again without reporting a failure. An answer with no text at all still fails.

### 1.5 WeCom: why it needs one more step

WeCom can only push to a **publicly reachable callback address**, while this implementation binds
**`127.0.0.1` only** and offers no option to bind `0.0.0.0` — exposing a callback endpoint that can
run commands on production should not be something a checkbox decides.

To make it reachable: terminate HTTPS on a machine that has a public address (nginx or similar) and
forward that port to your local listener over a **reverse tunnel**. VelaShell has remote port
forwarding built in (Session → Tunnels → remote forward); point it at
`127.0.0.1:<the callback port on the settings page>`.

---

## 2. The outbound MCP server

The `Mcp-Session-Id` returned by `initialize` is valid only for that server session. Subsequent requests without the header receive HTTP 400; an ID invalidated by a restart or idle eviction receives HTTP 404. On 404, send `initialize` again without the old ID and use the new ID for subsequent requests. The server negotiates MCP `2025-11-25` (and remains compatible with `2025-06-18`); newer sessions require a matching `MCP-Protocol-Version` on subsequent requests. POST requests must accept both `application/json` and `text/event-stream` and use `application/json` bodies. The server accepts only loopback Host/Origin values and caps each tool text result at 256 KiB (262,144 characters), appending a truncation notice when needed.

Lets Claude Code / Codex / Cursor and friends call VelaShell's tools the other way round: enumerate
sessions, read the terminal, run one-shot commands, read and write remote files. The tools are the
same ones the AI plugin's agent mode uses, plus a `use_session` so the external agent can pick a
machine (call `list_sessions` first).

### 2.1 Connecting

Tick the switch and copy the whole "How to connect" box. Claude Code:

```bash
claude mcp add --transport http velashell http://127.0.0.1:8391/mcp \
  --header "Authorization: Bearer <token>"
```

Other clients take the generic `mcp.json` snippet (the second block on the settings page):

```json
{"mcpServers":{"velashell":{"type":"http","url":"http://127.0.0.1:8391/mcp",
 "headers":{"Authorization":"Bearer <token>"}}}}
```

### 2.2 Why HTTP and not stdio

stdio assumes the client can start the server, and VelaShell is a desktop application that is
**already running** — an external agent cannot start it, and should not start a second one just for
this. HTTP only asks the user to paste one address into their agent's configuration.

### 2.3 Security

The following and §2.3a/§2.3b describe default approval behavior. Independent upload/download auto-approval using SDK 2.1.9 is integrated on the host development branch; see [§2.3c](#mcp-transfer-auto-approval) for the opt-in exception.

- **Binds `127.0.0.1` only**, with no option to bind anything else.
- **Every request must carry the token**, which is generated randomly and cannot be turned off.
  Listening on loopback is not the same as being safe — any process on this machine, including a
  page in the browser, can post to a local port, and the token is the only door. The settings page
  can regenerate it at any time (remember to update your agent's configuration afterwards).
- **The default mode is read-only.** Usable out of the box is not the same as writable out of the box. In "Chat" mode **no tools at all** are offered (`tools/list` is empty, without even `use_session`, and the initialize instructions suggest switching to Plan or Agent; since 2026-10-25 — before, it registered every tool like Agent).
- **There is no approval UI on this route** — an external agent runs in another process, so VelaShell
  cannot show it an approval card. "Ask every time" refuses ordinary writes requiring plugin approval.
  "Read-only auto" automatically permits only commands matching its read-only rules; ordinary writes require
  explicit "bypass". Root commands follow the next point; transfer-specific options are described in §2.3c.
- **Commands that need root are the exception** (since 2026-11-01): in Agent mode, a `run_command` with `elevated=true`
  is no longer refused at the plugin layer. Under every approval option it goes to the host, which shows its own root
  confirmation on your desktop (source plugin, real target and full command filled in by the host; NOPASSWD is confirmed too)
  and then a sudo password prompt when needed; the password never passes through the external agent or the model. The plugin
  can neither forge nor skip that step, so it is this route's human approval. While the prompt is open the external agent sees
  the task as `AwaitingUser` and should ask you to switch to VelaShell. A plain `sudo` inside an ordinary command has no
  terminal and fails as soon as sudo wants a password; the receipt's `hint` then points it at `elevated`. Non-elevated writes
  follow the previous point.
- **"Read-only auto" lets through only `run_command`s whose shape is known not to change anything** (tightened on 2026-10-25): `sudo` always asks and
  `env` is not on the list; `curl` / `wget` are allowed only for fetching an explicit http(s) URL to standard output (writing files, uploads,
  non-GET requests such as POST, custom headers, reading config files and non-http(s) protocols all ask); `ip` / `route` / `ifconfig` / `mount` /
  `hostname` / `date` / `dmesg` / `journalctl` and the like ask when given state-changing arguments, and so do their arguments containing quotes,
  backslashes, `$`, wildcards or braces; opening a connection is never among them.
- External MCP offers no `web_search` / `web_fetch`: web search is off by default, and this route does not read that switch in the AI settings
  (see [Automation and AI](11-automation-and-ai.md) §1.4a).
- "Allowed servers" restricts the external agent to a named set of machines (see below).

This one is **on by default**: loopback-only plus a mandatory token plus a read-only default mode is
a low enough risk, while "off by default" only adds the pointless step of hunting through a settings
page before an agent can be connected.

### 2.3a Large-file uploads and progress (SDK 2.1.1)

`upload_local_file` reads a file from **the machine running VelaShell**, not the external model's machine. Supply an absolute path on that machine for local MCP output. There is no longer a 32 MiB upload cap: an independent job quickly returns `transfer_id` and structured progress. External agents use `transfer_status` or `transfer_wait` (up to 30 seconds) for state, transferred/total bytes, speed and ETA. Wait expiry does not cancel the upload, and an MCP request deadline is not the background transfer's execution deadline.

The server does not wake an external model. Running is not success: verification and commit may continue after all bytes are transferred, and only `Succeeded` means complete. `transfer_cancel` uses the expected generation from the snapshot; accepting cancellation does not confirm remote termination. Never replay `Unknown` automatically; `transfer_resume` is available only when the host confirms safe recovery. Uploads preserve existing destinations by default; explicit overwrite still follows the configured write-approval mode. A single denial on this connection fails only that call and does not withdraw other queued transfers on it (denials on the IM route do, see 1.4). Every new upload also requires trusted desktop-host confirmation of the specific source/destination and overwrite policy, approving only that job. `Bypass` cannot skip it; missing prompt or desktop window means rejection. Plugin management can revoke upload leases, requesting cancellation without promising rollback of already committed files. IM platform file limits and chat attachments are unchanged; the next section covers new download behavior. See [Automation and AI §1.6](11-automation-and-ai.md#16-ai-file-uploads-and-progress-sdk-211) for the full tool contract.

### 2.3b Background downloads and explicit queries (SDK 2.1.2)

`download_remote_file` removes its former 32 MiB cap and returns a background receipt rather than waiting for the whole file. The file lands on **the machine running VelaShell**, not the external model's machine; a given `local_path` must be a fully qualified absolute path on that machine (relative forms such as `C:foo` or `\tmp\x` on Windows are rejected) and is normalized before approval. Remote-link saves also remove the former 64 MiB cap, using independent scopes/cards without fabricating model calls or notices. Query Download direction, Approval/Transfer/Verification/Commit phases and 64-bit progress through `transfer_status` / `transfer_wait` (at most 30 seconds); the server does not wake external models. Expiry/request cancellation does not stop jobs. Explicit `transfer_cancel` requests cancellation; Unknown/TimedOut without stop confirmation does not mean side effects ended. Never automatically redownload; downloads cannot resume.

Default `overwrite=false` and explicit replacement approval apply. A separate download host lease confirms plugin, actual session, remote source, final local destination and overwrite policy for every job. Bypass/a save picker cannot skip it; missing desktop prompt means rejection. Revocation cancels pending/active jobs and withholds subsequent results, without promising rollback of committed destinations. Stop ends model waiting only; entry destruction/plugin deactivation/authorization reload clean up jobs. Terminal results are consumed once, never a second tool result for the original CallId. `send_file` cannot read a download destination or an old same-name file before successful commit; outbound approval/directory/IM platform limits remain.

Safe commit supports Windows fixed local NTFS and local filesystems on Linux/macOS (x64, arm64), pinning the destination directory chain before approval and committing atomically relative to the pinned parent. UNC, 9p/SMB/FUSE/NFS and other filesystems fail explicitly before approval, without a direct-final-path fallback. Length/before-and-after metadata/available digest checks are not an atomic remote snapshot guarantee. Resource budgets, user throttling, model context and attachment limits remain. The download contract is officially published in SDK 2.1.2, and the AI plugin's minSdkVersion is 2.1.2; macOS is verified only through CI, and no real-flow acceptance is claimed. See [Automation and AI §1.7](11-automation-and-ai.md#17-dual-entry-background-ai-downloads-sdk-212).

<a id="mcp-transfer-auto-approval"></a>

### 2.3c Automatic upload and download approval (SDK 2.1.9)

**SDK 2.1.9 is published, with integration on the host development branch and the AI plugin's minimum SDK version raised to 2.1.9.** Users need a host version containing the feature. Focused automated tests have passed; real SSH / GUI end-to-end acceptance remains unverified.

Select the independent "Automatically approve MCP downloads" (`AutoApproveDownloads`) and "Automatically approve MCP uploads" (`AutoApproveUploads`) switches under **AI: Collaboration → External MCP**. Both default off. In Agent mode, enabling a direction and saving removes per-transfer plugin approval and host confirmation for that direction's MCP transfers, even with the general approval mode set to Ask or Read-only auto. Plan/Chat mode does not gain transfer tools, and disabled tools remain disabled.

Automatic approval includes explicitly requested `overwrite=true`; it does not change the no-overwrite default. It applies only to this external MCP entry point: desktop AI, remote-link saves, IM and other plugins are unaffected. Ordinary commands, root confirmation, server scope and path validation retain their rules. Turning a direction off and saving restores the original approval flow for new jobs. General `Bypass` alone still cannot skip host transfer confirmation.

The host rereads saved policy for each job and checks the bound AI plugin identity, transfer origin and direction switch together, rather than trust a request claiming approval. Jobs retain separate leases, ownership checks, explicit cancellation and plugin-management revocation. Cancellation approval uses the direction of a job registered to the current run, so revoked metadata-read authorization does not block cleanup. Revocation requests cancellation of pending/active jobs without promising rollback of committed files. It does not clear the persistent switches; turn a switch off and save to stop subsequent automatic approvals.

See [SDK §3.3g](../sdk/sdk-reference.md#mcp-transfer-approval) for the contract and dependency versions.

### 2.4 Configuring "Allowed servers" (reworked 2026-09-05)

The UI is a dropdown plus — when restricted — a **checklist**, the very same one used by
"Authorized chats":

| Option | Meaning |
| --- | --- |
| **Unrestricted** (default) | The external agent can operate any connected machine |
| **Only the ones checked below** | Only sessions matching the checked saved profiles are visible |

> The old multi-line textbox that wanted hand-typed `user@host:port` entries **has been removed.**
> Three reasons:
>
> 1. **A live session carries no name.** The SDK's `SessionInfo` has only host, port and username;
>    the name lives on `SavedSessionInfo`. Any "match by name" rule must first map the live session
>    back to a saved profile and compare field by field — and that logic already exists as
>    `SavedSessionScope.Matches`, with tests guarding it.
> 2. **Names get renamed and duplicated; a saved profile's id does not.** So the UI checks names,
>    but what gets **stored is the `SavedSessionId` plus the group name**.
> 3. The usual hazard of hand-typing: one typo and the external agent can reach nothing at all,
>    with no visible indication of what is wrong.
>
> **Out-of-scope sessions simply do not exist** as far as `SessionTargets.ResolveAsync` is
> concerned — it never answers "that one is not on the list; the list is A, B, C", because such an
> answer is itself a probing interface.

**The default is deliberately the opposite of IM authorization**: MCP defaults to *unrestricted*,
whereas IM authorization treats an empty list as *nobody gets through*. The reasoning is that this
route is already bounded by loopback, a mandatory token and a read-only mode; additionally locking
down the user's own Claude Code / Codex stops no attacker — only the user.

**Upgrade migration** (`NormalizeScope` runs on both read and write):

| Old list | Result |
| --- | --- |
| Empty | Unrestricted — byte-for-byte the pre-upgrade behaviour |
| Non-empty, entries resolve | The matching machines are checked |
| Non-empty, **nothing resolves** | Restricted with nothing checked = **no machine at all**, *not* a fallback to "allow everything" |

---

## 3. When the machine is not connected, it can connect one itself

The agent on both routes used to be able to act **only on machines the user had already connected**:
if whoever was on duty closed that tab last night, a "is the production disk full?" in the group got
"connect one first" back. It now has three tools:

| Tool                  | What it does                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------- |
| `list_saved_sessions` | List the configurations **saved in the session tree** (including ones not connected right now); anything already connected comes back with its session id |
| `open_session`        | Connect to one of them                                                                                        |
| `close_session`       | Close a session **it opened itself**                                                                          |

### 3.1 The gate: it cannot connect to a machine you never saved

- The argument is a **configuration id**, not a host and port — which machines exist is something you
  decide in the session tree first;
- **Not one byte of credentials passes through the plugin.** Passwords, passphrases and fingerprint
  confirmations are all handled by the host's own dialogs;
- `close_session` **only closes what it opened**. It cannot touch the tabs you opened — an interface
  that can hang up a terminal somebody else is using should not exist.

### 3.2 Two confirmations, asking two different questions

`open_session` is the only tool that goes past two humans:

1. **This turn's approval** (reply `y`/`n` in the chat, press the approval card in the panel) — it
   asks "do we let it do this, this time";
2. **The host's confirmation dialog** (on your own desktop, showing the agent's **stated reason
   verbatim**) — it asks "do we let *this plugin* connect machines on my behalf".

The second one offers "always allow", and **that is what makes the unattended route work**: you
approve once at your desk, and from then on the bot in the group can connect by itself. To take it
back, revoke it on the plugin manager page (revoking there is all-or-nothing — the terminal-write
grant goes with it).

The reason is shown to you **verbatim**, never reworded. An agent that supplies no reason has the
call sent straight back to be rewritten — a confirmation dialog with no reason is just a button
people press blind.

### 3.3 How the modes relate to this route

- In **plan mode** `open_session` / `close_session` are not registered at all: planning means "say
  how you would do it first", and nothing should move at that step. `list_saved_sessions` is
  read-only, so it stays;
- The **outbound MCP route** has no approval UI, so `open_session` only works when "bypass approval"
  is selected ("ask every time" means refuse everything, and "read-only auto-allow" only clears
  commands with no side effects — opening a connection is not one). The server instructions mention
  this route only in that case: promising something that always hits a wall is worse than not
  mentioning it.

---

## 4. Known limits

- **WeCom needs a public entry point** (see 1.5).
- **Feishu card buttons** are not wired up: approvals are text replies.
- The bridge only handles **text messages**; images, files and rich text are not parsed yet.

---

## 5. Troubleshooting

| Symptom | Usually means |
| --- | --- |
| [Test] says "credentials OK, but the long-connection endpoint was refused" | Feishu: event subscription is not set to the long connection, or the new version was never published |
| @-ing it in a group does nothing | The chat is not on the allowlist (check whether the bot replied once with the chat id), or the bot was never added to the group |
| A 401 prefixed with `<provider> / <model>` | The **model provider** refused, not the chat platform — check that provider's key or sign-in state in the AI settings |
| An error starting with `Feishu … failed` | That one really is the chat platform |
| It answers sometimes and not others | The same Feishu app credentials are running on two machines (the platform delivers to one client at random) |

Switching models or signing in again **does not require restarting the bridge** — the AI settings are
re-read every turn, so the next message picks them up. "Fetch models" in the AI settings never prunes the
bridge's model, the active selection or any model in the failover chain, even if a relay's list
temporarily leaves one out. If the model the bridge is pinned to has been deleted, the bot replies “The model this bridge is pinned to has been
removed from VelaShell. Pick another one in AI collaboration settings — the bridge does not switch to a different model on its own.” and sends no
request, instead of falling back to the first model overall (since 2026-10-25); a bridge that follows the chat panel is unchanged. Only channel credentials and allowlists need a
save on the settings page (which restarts the channels with the new configuration).
