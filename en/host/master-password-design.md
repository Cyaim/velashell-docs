# Optional Master Password: Design and Implementation

> Date written: 2026-10-25 (draft); rewritten against the implementation on 2026-10-31　　Baseline code: host `feat/master-password` (based on `dev` 0ffdecf3)
>
> Status: **implemented (second step)**. The maintainers settled the six decision points of §9 on 2026-10-31 (along the draft's leanings); wherever the text and the implementation differed, the text below follows the implementation.
> The third step, quick unlock (Windows Hello / Touch ID as an alternative to the master password and the recovery code), was implemented in code on 2026-12-02, see §11; real-device verification and macOS signing are still outstanding.
> On 2026-12-02 the maintainers changed when unlocking happens: while locked, the whole main window is covered by a lock screen and nothing can be done until it is unlocked (replacing "one cancellable unlock dialog, and the app keeps working after cancelling"); see §5 and decision 1 in §9.
>
> Related: [System-keychain and sudo credential fill feasibility research](system-keychain-and-sudo-credential-fill-feasibility-research.md) (its 2026-10-25 erratum at the top describes how the first step was implemented),
> [Credential manager integration design](credential-manager-integration-design.md) §5.5 / §5.7 (build points, interactive / non-interactive resolution), [settings-audit](settings-audit.md) R-04,
> [Interaction and UI specs](interaction-and-ui-specs.md) §7 / §14.7 (the status-bar lock entry, the settings rows and the dialogs).

## 0. Conclusion first

- The master password is an **optional** second layer, off by default. Once on, what the system keychain (macOS keychain / Secret Service) or the Windows DPAPI file holds
  is no longer the local encryption key itself but **the local key wrapped with a key derived from the master password**: both the keychain entry and the master password are needed to open it.
- **Existing `enc1:` ciphertexts do not change by a single byte.** The master password wraps the local key (the data encryption key, DEK), not each ciphertext — turning the master
  password on, off or changing it rewrites only a few dozen bytes of wrapping, takes seconds and never touches the database. KeePass / Bitwarden / 1Password do the same.
- Unlocking (changed 2026-12-02): while locked, everything below the main window's title bar is covered by a **lock screen**; menus, shortcuts and other windows cannot be used, and nothing can be seen or done until it is unlocked. The lock screen takes the master password or the recovery code, and with quick unlock on it starts Windows Hello / Touch ID as soon as it appears. Only when unlocking is impossible (the header is missing, the keychain is unavailable) can the user "continue without unlocking": the app then keeps working, saved passwords cannot be read, and the lock entry on the left of the status bar tries again at any time.
  Automatic reconnects, the batch reconnect after waking from sleep, tunnel auto-rebuild and automatic Gist sync treat it as "locked" and **never show the dialog**; plugins reading or writing secrets **wait for an interactive unlock** in this round (§6).
- **Forgetting the master password = the saved secrets are void; there is no back door.** Turning it on creates a recovery code by default (skippable), which opens it too; with neither, "Forgot the master password?" starts a new key,
  keeping the old wrapping, header file and the old ciphertexts in the database (they can still be opened if the password comes back to mind).

## 1. Where the first step left things

- `MasterKeyResolver` resolves a **key ring** (one or more 32-byte DEKs; the first encrypts, decryption tries each in turn); on macOS / Linux each key is one keychain entry
  (id = the first 128 bits of a domain-separated SHA-256(DEK)), and `secret.key.ref` in the data directory lists only the ids; on Windows it is the DPAPI-wrapped `secret.key`; when the keychain is unavailable it falls back to a plaintext `secret.key`.
- `ISecretProtector` is a synchronous `string → string`, with callers all over the session repository, shared credentials, Gist, plugin secrets and the plugin trust store; `TryUnprotect` can say truthfully that something could not be decrypted.

## 2. Threat model: what a master password adds

| Scenario | First step (keychain) | With a master password |
| --- | --- | --- |
| The data directory is copied / backed up / synced to a cloud drive | Stopped | Stopped |
| Another program running as the same user reads the keychain entry (macOS entries are open to any application; Secret Service is open to processes in the session once unlocked; DPAPI to the user's own processes) | **Not stopped** (same level as the former 0600 file) | Stopped (the master password is needed too) |
| Keychain / keyring files leak together with the login password; DPAPI after a domain administrator resets the account | Not stopped | Stopped |
| Someone sits down at your logged-in, unlocked computer and opens VelaShell | Not stopped | Stopped while locked (§5 automatic locking) |
| Reading process memory or keylogging after unlocking | Not stopped | **Not stopped** (stated plainly, not promised) |
| In-process plugins (same process as the host) | Not stopped | Not stopped after unlocking; isolated plugins still reach only their own secrets through `ISecretsApi` |

## 3. Key hierarchy and storage format

```
master password ──Argon2id(salt, m, t, p)──► KEK (32 bytes, zeroed as soon as wrapping / unwrapping is done)
recovery code (128 random bits) ──HKDF-SHA256(recovery-salt)──► RK (likewise)
                                              │ AES-256-GCM (random 12-byte nonce, associated data = VSMP1 ‖ kind ‖ wrap id)
DEK (every key in the first step's ring) ──────►  record = kind ‖ wrap id ‖ nonce ‖ tag ‖ GCM(KEK or RK, DEK)
```

- The **KDF header** (salt and parameters, not secret) lives in `secret.key.mp` in the data directory: `version=1`, `kdf=argon2id`, `m`, `t`, `p`, `salt` (16 random bytes, base64),
  `recovery-salt` (only when a recovery code was created) and `state` (`active` / `enabling` / `disabling`, see §7). Parameters out of a sane range (m above 1 GiB, t above 64, p above 16) are treated as unreadable —
  so a header edited to huge values cannot stall unlocking. The whole key ring shares one KEK (one derivation opens them all).
- The **wrapping** (the value of each keychain entry, or the content of the key file) changes from "32-byte DEK" to the magic `VSMP1` ‖ one or more **records** of 69 bytes each:
  kind (1 byte, `P` = master password, `R` = recovery code) ‖ wrap id (8 bytes, = the first 64 bits of a domain-separated SHA-256(kind ‖ the matching salt)) ‖ nonce (12) ‖ tag (16) ‖ ciphertext (32).
  Normally two (one for the master password, one for the recovery code; one if the code was skipped). While changing the master password there is briefly one more (§7); records whose wrap id does not match the current header are leftovers of that transition, unused when unlocking and removed after a successful unlock.
  With quick unlock on there is one more record of kind `H` (§11), and the header gains the `quick-unlock*` lines. When parsing, **records of unknown kinds are accepted, kept as they are and not used for unlocking** (since 2026-12-02; earlier versions only know `P` / `R`, see the downgrade note in §11).
- The entry id is still derived from the DEK and does not change — so the first step's rule "an entry whose content does not match its id is neither used nor touched" protects wrapped entries for free: an older version that does not know `VSMP1` only reports "not found" and creates a new key, never overwriting.
  After unwrapping the key proves itself against the id the same way: a key that unwraps but is not the one the entry is named after (the entry was swapped) is not used.
- **Windows**: the content of `secret.key` changes from `DPAPI(DEK)` to `DPAPI(VSMP1 ‖ records)`; the same goes for platforms that fell back to a plaintext file (`VSMP1 ‖ records`, where the master password is then the only barrier). Replacing the key file always writes a temporary file, flushes it and renames it over.
- Verification: the GCM authentication tag is the master password check; no separate verifier is stored (one less thing to compare against offline). The recovery code is 128 random bits (plus one checksum byte, written as 28 Crockford base32 characters in groups of 4)
  and does not fear offline enumeration, so it is derived with HKDF rather than Argon2id; the checksum byte only lets a one-character typo be reported as "mistyped" instead of "wrong", and does not count as a failed try.
- **The source of truth is the wrapping format itself**, not `AppSettings.MasterPasswordProtection`: settings import and Gist sync can both change that boolean.
  The field is only a display mirror (the settings page writes back the actual state), registered in `SettingsCategories.StateFields` (not exported, import keeps the local value, not audited); cloud sync clears it before pushing and keeps the local one when pulling.
- **How "on" is decided** (at resolution): a wrapping was found → on; the header exists and no wrapping was found but some entry could not be asked this time (keychain unavailable) → treated as on, locked, unable to tell whether it can be unlocked (`KeysUnavailable`);
  the header exists, no wrapping, and every slot was asked → a header in `enabling` / `disabling` is deleted (enabling broke off before wrapping anything / disabling already wrote everything back), an `active` one is renamed to `secret.key.mp.orphaned-<timestamp>` and kept, the app continues as off, and the message center explains it;
  wrappings without a header (`HeaderMissing`) or with an unreadable header (`HeaderUnreadable`, kept as is) → on and impossible to unlock; only "Forgot the master password?" helps.
- While on, resolution **neither creates nor migrates any key**: a new key the master password does not cover would quietly switch the protection off. The first step creates a temporary local key when the keychain is unavailable; that is not allowed while on.
- Alternative (not adopted): with the master password on, keep the key only as a wrapped file in the data directory and delete the keychain entries — the data directory plus the master password would move to another machine,
  but with a weak master password this falls back to "get the directory and brute-force it offline", the opposite of what the first step is for; moving machines already has connection export and end-to-end sync.

## 4. KDF: Argon2id

- Parameters: m = 64 MiB, t = 3, p = 1 (the second recommendation of RFC 9106 §4 is m = 64 MiB, t = 3, p = 4; the OWASP minimum is m = 19 MiB, t = 2, p = 1), about 0.3–0.6 s on a mainstream laptop.
  The maintainers decided on 2026-10-31 not to lower them for low-end machines. Parameters are stored in the header; when the header's parameters are not the current defaults, the next successful unlock with the master password re-wraps with new parameters and a new salt (rehash, using the three steps of "Change" in §7), with no one-off migration.
- Implementation: the BCL has no Argon2. The host already carries BouncyCastle.Cryptography through `VelaShell.Ssh` (it provides Argon2id for `.ppk` v3), so Infrastructure references the same package explicitly and adds no dependency;
  the comment in `src/Directory.Packages.props` records this new use (the "no second use" in `VelaShell.Ssh/README.md` refers to the inside of the SSH library).
- Derivation runs on the thread pool (64 MiB of memory, a few hundred ms of CPU), with the dialog in a busy state and its buttons disabled; once started a derivation runs to the end, even if the wait is cancelled.
- Online guessing: after the n-th consecutive wrong entry the next try waits 2^(n-1) seconds (1, 2, 4… capped at 30 s), counted down in the dialog; nothing is locked out or deleted, and the count lives only in this process.
  Offline guessing is held back only by the parameters and password strength: a new master password shorter than 12 characters shows "at least 12 characters or a passphrase" — a hint, not a block. The password box is `SecurePasswordBox` and takes printable English characters only (same as the other password boxes).

## 5. Unlocking, the locked state and saving

- **When to unlock / the lock screen** (changed by the maintainers on 2026-12-02, replacing the 2026-10-31 "one cancellable unlock dialog"): while the master password is on and locked, everything below the main window's title bar is covered by the lock screen (`LockScreenView`),
  and the title bar keeps only the window buttons; the other layers in that row become fully transparent and stop hit-testing (not `IsVisible = false`: the terminal would be measured at zero size and send the size change to the remote; nor can the lock screen's own background be relied on, since background tokens are transparent when a background image is set).
  Menus, the command palette and shortcuts do nothing (no key bindings are registered, and the command entry points check again); among other windows, modal dialogs are closed (as if cancelled — they keep the main window disabled) and modeless ones are hidden and shown again with their original owner after unlocking.
  At start-up the lock screen covers the window as soon as `secret.key.mp` exists (the first frame never shows the session tree) and is lifted if it turns out not to be locked; it also comes up after locking manually, after idle and when the system locks.
  On the lock screen: the master password (Enter), "Unlock with the recovery code", "Forgot the master password?"; with quick unlock on there is "Unlock with Windows Hello / Touch ID", started once automatically when the lock screen appears with the window in front (otherwise when the window next comes to the front),
  and when the device supports it but it is off, a hint says it can be turned on in Settings after unlocking. After unlocking with the recovery code the lock screen goes on to ask for a new master password ("Later" is allowed).
  When unlocking is impossible (`HeaderMissing` / `HeaderUnreadable` / `KeysUnavailable`) no input is shown, only "Continue without unlocking" and "Forgot the master password?" — when no password can open it, the user must not be shut out;
  after continuing, the lock entry on the left of the status bar (click it to bring the lock screen back while locked, or to lock right away while unlocked) tries again at any time.
  Interactive requests (sessions restored at start-up, plugins reading secrets…) wait for the lock screen; an external launch waits for it before the confirmation dialog.
  Sessions restored at start-up wait for the unlock at the same time and share that one dialog.
- **Semantics while locked**: `AesSecretProtector` has no usable key ring → `TryUnprotect` is false and `Unprotect` returns the ciphertext as is (exactly the first step's "key not obtained" path, which callers already handle);
  `Protect` throws `SecretsLockedException` for new plaintext (a value that is already ciphertext is still returned as is, idempotently); `ISecretProtector.IsLocked` says so.
- **Repositories freeze secret fields at the stored copy while locked**: a connection's password / key passphrase / plugin secrets, a shared credential's password / passphrase, the proxy password in settings — a value that is already ciphertext is stored as is,
  anything else takes the copy currently in the database (empty if none), and the other fields are saved as usual. New plaintext cannot get in, and the old value is not replaced by an empty copy (one with "Remember password" off, one stripped after a cancelled unlock)
  or by plaintext decrypted before locking that is still in memory. The one-off import of an old `sessions.json` is postponed until unlocked.
- **Asynchronous gate** `IMasterPasswordGate { bool IsEnabled; bool IsLocked; Task<bool> EnsureUnlockedAsync(bool interactive, CancellationToken); event Unlocked; event Locked; }`,
  with the management entry `IMasterPasswordService` (unlock, unlock with the recovery code, lock now, turn on / off / change / forget, status). Concurrent interactive requests share the result of one dialog; after the user cancels, all waiting requests get false together instead of one dialog each;
  the UI layer registers `IMasterPasswordPrompt` (modal to the currently active window); when the container has none (headless, tests) interactive requests can only be false.
- **Entry points that use secrets go through the gate**: the connection build points (connections you start, opening SFTP / FTP / plugin documents and plugin terminals, background connections of the tunnel panel) each get one line in front of the existing build point:
  when the connection would use saved secrets (a stored password / passphrase / plugin secrets, a shared-credential reference, a jump host) and it is locked, the dialog comes first; once unlocked, ciphertext loaded while locked is replaced with the plaintext the database can now decrypt;
  if cancelled, **plaintext left in memory from before locking is not used either** — this copy's saved secrets are stripped, the sign-in dialog asks for this one time, and saving it back after connecting leaves the stored copy alone.
  Editing a connection that has saved secrets, saving a shared credential, importing connections (Xshell / WinSCP / OpenSSH / connection files), saving the Gist token / passphrase and a manual sync also show the dialog first; cancelling saves the other fields and says plainly "Not unlocked: the password was not saved this time".
- **Automatic locking** (decided 2026-10-31: off by default, optional): "Lock after idle (minutes)" looks only at keyboard, mouse, wheel and touch input in this app's windows (tunnel class handlers on every top-level window);
  terminal output streaming by does not count; "Lock when the system locks" can currently only be read on Windows (`SessionFlags` of `WTSQuerySessionInformation`; if it cannot be read nothing is locked);
  macOS / Linux have no reader yet, so the settings page does not show that option (so it cannot be on without working). The check runs every 5 seconds on a thread-pool timer; unlocking resets the idle timer.
- **Locking = zeroing the DEKs in memory** (`CryptographicOperations.ZeroMemory`) and going back to locked; encryption and decryption run under the same lock, so locking never interleaves with an encryption in progress.
  The session tree is then re-read (repositories return ciphertext while locked), and manual reconnects and new connections need an unlock. **Not cleared**: connected sessions and open FTP connection pools keep working;
  the proxy password stays in memory (otherwise every proxied connection would break); the in-memory copy of an open tab's profile is not scrubbed, but reconnecting or cloning it while locked goes through the gate.
- **Unlock dialog**: shares its view model (`MasterPasswordDialogViewModel`) with the lock screen; the password box is a `SecurePasswordBox` there too, never copied to the clipboard or history. The dialog now appears only when the lock screen cannot be used: there is no main window (the headless shell),
  or a modal dialog is open (which only happens after continuing without unlocking). Modal to the currently active window; can switch to "Unlock with the recovery code"; when the header is missing / unreadable or the keychain did not open it says so directly, leaving only Cancel or "Forgot the master password?".

## 6. Automatic reconnects and background tasks

The same table as the [credential manager integration design](credential-manager-integration-design.md) §5.7 (its "vault locked" is "master password locked" here):

| Trigger | Mode | While locked |
| --- | --- | --- |
| A connection started by the user, a manual reconnect (Ctrl+R / Enter / "Reconnect"), opening SFTP / FTP / plugin documents, plugin `Sessions.OpenAsync`, restoring sessions at start-up, starting a tunnel manually | Interactive | Show the unlock dialog (one at a time) |
| The automatic reconnect timer, `ReconnectAllAfterResume` after waking from sleep | Non-interactive | No dialog; the tab's failure overlay says "Locked: automatic reconnects never show the unlock dialog. Once you unlock this tab is retried once; you can also reconnect with Enter or Ctrl+R"; after a successful unlock each pending tab is retried once |
| Tunnel `AutoReconnectAsync` | Non-interactive | No dialog, no back-off; the panel says it rebuilds after unlocking; each is retried once after unlocking |
| Automatic Gist sync | Non-interactive | Skip this round and log a line (`[Sync] Skipped: saved secrets are locked…`); a manual "Sync now" shows the dialog first |
| Plugins reading / writing secrets (`ISecretsApi.GetAsync` / `SetAsync`) | Interactive (decided 2026-10-31) | Wait for an interactive unlock first (show the dialog, or wait for the one already open); cancelling throws `PluginPermissionDeniedException` (the closest meaning the current SDK can express — "the user did not allow the read", wire code `permission-denied`, restored the same way for isolated plugins over RPC). **Never return null**: the plugin would think the secret does not exist, ask the user to enter it again and overwrite the old value. Deleting needs no decryption and goes ahead |
| Connection diagnostics | — | Not gated in this round: while locked, step 4 gets ciphertext it cannot decrypt and is marked as needing the user, as "the saved password cannot be decrypted" (same as the first step) |
| Plugin trust store | — | Start-up does not wait: discovery and bundled plugins proceed; plugins installed in the user directory have their receipts verified only after unlocking (no dialog). Plugin-manager queries do not wait and say "locked" rather than "unreadable" (that message advises a reset); installing a plugin and trusting a publisher show the dialog first |

Same reasoning as the credential manager design: when the network comes back and 20 tabs reconnect at once, an unlock dialog the user cannot attribute to anything must not pop up (phishing concerns).

The SDK also has a separate "locked" contract written (velashell-plugin-sdk branch `feat/secrets-locked`, available from TBD): `SecretsLockedException` (derives from `InvalidOperationException`),
`ISecretsApi.SupportsLockedState` (default false), `HandshakeResponse.SupportsSecretsLocked`, the wire code `secrets-locked` and `FakeSecrets.IsLocked`. A host that declares the capability throws it from reads / writes while locked instead of prompting;
**the host does not use it in this round**; whether background secret reads become non-interactive is decided after the SDK release.

## 7. Turning on / off / changing / forgetting

Every step touches only the wrapping, never the ciphertext; each slot counts only after "write the new value and read it back byte for byte"; if any slot cannot be asked right now (system keychain unavailable), nothing is done —
that slot's state is unknown, and changing the others could leave a key that can never be opened again.

- **Turn on** (Settings → General → Privacy & Security, restoring the R-04 row): enter twice, strength hint, tick "I understand: if I forget the master password (and have no recovery code), saved passwords cannot be recovered", "Also create a recovery code" ticked by default →
  read every slot afresh (every entry in the list + the local key file; every key in use must be in some slot, otherwise refuse) → write a header with `state=enabling` first → derive the KEK (and RK) →
  write each slot's wrapping and check it → switch the header to `active`. If a slot cannot be written: slots already wrapped are written back as plaintext and the header deleted, back to "off" as a whole; if the rollback cannot be written either, it says so plainly — "the master password is now on; unlock with the one you just entered"
  (the header stays `enabling`, and the next unlock wraps the slots still in plaintext). The recovery code is shown only in this step.
- **Turn off**: enter the current master password → open every wrapping (each must open) → mark the header `disabling` → write each plaintext DEK back (the first step's form) → delete the header. A failure halfway writes the original wrapping back and sets the header back to `active`;
  a power cut after everything was written back makes the next start (no wrapping left, header `disabling`) delete the header, and one halfway through is finished at the next unlock with the master password.
- **Change**: old + new → open every wrapping → new header (new salt, default parameters, the recovery code's salt kept) → ① **add** the new master password's record to each slot (the old record and the recovery record stay) → ② swap the header atomically → ③ remove the old record.
  Broken off after ① the old master password still opens it (the new records do not match the current header and are cleaned at the next unlock); after ② the new one opens it; an unfinished ③ only leaves an unused record. Failures in ① and ② write the original bytes back and leave the header alone. The recovery code is unaffected.
- **After unlocking with the recovery code**: you are asked to set a new master password ("Later" is allowed; the recovery code still works at the next start), done like "Change"; the recovery code keeps working. A slot the recovery code cannot open (one wrapped after a downgrade, without a recovery record) cannot be re-wrapped in this step;
  the old header is copied to `secret.key.mp.superseded-<timestamp>`, so remembering the old master password can still rescue it.
- **Forget**: "Forgot the master password?" on the lock screen (or the unlock dialog) → explain the consequences → confirm "Start a new key": the header, the list and the key file are renamed and kept (`.forgotten-<timestamp>`, not deleted; old keychain entries are untouched),
  a new local encryption key is started and the master password turned off. From then on it follows the first step's "entry not found" notice path: passwords are entered again when connecting; the plugin trust store cannot be read either and must be reset on the plugin manager page.
  If the password comes back to mind, renaming those files back restores everything (an automated test covers this path).
- **Audit**: turning on / off / changing (including setting a new one after recovery) / forgetting each records one `settings` audit entry (`master-password-enabled` / `-disabled` / `-changed` / `-reset`), the action only (whether a recovery code was created when turning on, the kept file names when forgetting), never any password material.

## 8. Migration and compatibility

- First step → second step: wrapping happens once, only when the user turns it on; nothing changes for those who don't (resolution, migration and fallback are byte-for-byte the first step's).
- Downgrading to a version that does not know `VSMP1`:
  - **macOS / Linux**: the wrapped entry does not match its id → the old version reports "not found", creates a new key and overwrites nothing; saved passwords cannot be decrypted in the old version. After upgrading again, that new plaintext key is not used while locked; unlocking with the master password wraps and merges it, and both old and new passwords decrypt.
  - **Windows** (and any case with only a key file, no keychain): the old version reads `DPAPI(VSMP1 ‖ records)` merely as "the key file is unusable", renames it to `secret.key.unreadable-<timestamp>` and creates a new key (no overwrite).
    After upgrading again the header matches no wrapped key → it is renamed to `secret.key.mp.orphaned-<timestamp>`, the app continues as off, and the message center explains it; passwords saved before the downgrade must be entered again.
    〔Known limitation〕The wrapped key is not recovered automatically from `.unreadable-*`: Windows has a single key-file slot that cannot hold two keys; all files are kept, and renaming them back by hand (after removing the `secret.key` the old version created) restores it.
- Multiple devices: the master password only covers this machine; the end-to-end passphrase of cloud sync is a separate thing, neither merged nor reused (so one leaked passphrase does not compromise both).

## 9. Decisions (settled by the maintainers on 2026-10-31)

1. When to unlock: one unlock dialog after the main window appears, cancellable; after cancelling, a lock entry stays in the status bar to unlock later.
   — Changed on 2026-12-02: while locked the lock screen covers the window and nothing can be done until it is unlocked; only when unlocking is impossible can the user continue without unlocking (§5).
2. Automatic locking: none by default; optional "lock after N idle minutes" and "lock when the system locks", wired up right away (the system lock can currently only be read on Windows; the option is not shown elsewhere).
3. Recovery code: turning it on creates a random 128-bit recovery code (skippable) that can also unwrap the DEKs (one more wrapping).
4. Plugin `ISecretsApi` while locked: the host first "waits for an interactive unlock"; cancelling maps to the closest meaning the current SDK can express (`PluginPermissionDeniedException`), never null;
   a separate "locked" contract is written in the SDK (end of §6), not used by the host in this round.
5. Windows Hello / Touch ID as an unlock method (item 2 of §8 in the [research](system-keychain-and-sudo-credential-fill-feasibility-research.md)): left for a third step, not done.
   — On 2026-12-02 the third step was implemented as an alternative key (the same shape as the recovery code, not a second factor), see §11.
6. Argon2id fixed at m = 64 MiB, t = 3, p = 1, not lowered for low-end machines; parameters are stored in the header, and later tuning goes through rehash.

## 10. Tests

All run on Windows; the real-device macOS keychain / Linux Secret Service paths are only compiled in CI and exercised with the fake keychain (the real keychain round trip behind `VELASHELL_KEYCHAIN_TESTS=1` was not run).

- `MasterPasswordFormatTests`: round trips and rejections of the header, the wrapping and the recovery code (out-of-range parameters, truncation, duplicate keys, a record moved to another kind); while locked `Protect` creates no new key, `TryUnprotect` is false,
  and no temporary key is created when the keychain is unavailable; unlocking, the 1 / 2 / 4 … 30-second back-off after wrong entries, the recovery code (a typo does not count), zeroing on lock; an entry that unwraps but mismatches its id is not used; finishing an enable / disable that was interrupted;
  downgrade — a verbatim copy of the first step's resolver (a test fixture) reads the wrapped entries: no overwrite, a new key, and after upgrading again and unlocking both old and new decrypt; on the Windows path the header is renamed and kept.
- `MasterPasswordOperationsTests`: turning on / off / changing loses none of the DEKs when writing fails halfway, when the rollback also fails, and when the keychain is unavailable; a change broken off after adding records / after the header swap leaves a password that opens it, and leftovers are cleaned;
  setting a new master password after the recovery code, which keeps working; forgetting keeps everything and renaming back restores it; a header with old parameters is rehashed after unlocking; a settings import with a hand-written `masterPasswordProtection: true` changes neither the local value nor the actual state; one audit entry each, with no password material.
- `MasterPasswordLockedStateTests`: non-interactive never prompts, ten concurrent interactive requests show one dialog, all get false after a cancel; repository freezing (connections, shared credentials, the proxy password — including a copy decrypted before locking not being wiped, and filling it in after unlocking);
  Gist skips the round while locked instead of asking for a new token; plugin secrets are never read as null while locked, and deleting still works.
- Host: `MasterPasswordConnectFlowTests` (automatic reconnect while locked never prompts, says why and retries exactly once after unlocking; manual reconnect prompts; after a cancel the plaintext in memory is not used; connections without saved secrets are not gated),
  `MasterPasswordAutoLockTests` (no locking by default, the idle timer and its reset on unlock, no locking when the system state cannot be read, reading "not locked" for this session on Windows), `MasterPasswordDialogUiTests` (each dialog mode and the headless chrome spec),
  and two new `NotificationSourcesTests`; `MasterPasswordLockScreenTests` (locking covers the window and no command runs, interactive requests wait for the lock screen, after the recovery code the lock screen stays to set a new password, continuing without unlocking when it is impossible,
  the provisional cover is lifted when it turns out not to be locked, no lock screen without a master password) and `LockScreenUiTests` (headless: typing the master password and pressing Enter unlocks, quick unlock starts once when the lock screen appears, and the button unlocks after a cancel).

## 11. Third step: quick unlock (Windows Hello / Touch ID, 2026-12-02)

### 11.1 What it is

- **An alternative key, not a second factor.** The wrapping gains one record of kind `H` (0x48), next to the master password and the recovery code: any one of the three unwraps the DEKs. It removes the chore of typing a long passphrase every time; it does not raise resistance to offline guessing
  (that still rests only on the master password's strength and the Argon2id parameters), nor lower it: the platform's copy cannot be taken out without Windows Hello / Touch ID verification (see 11.2), so someone who only copies the data directory and the keychain entries still cannot unwrap.
- **The master password record is always there.** When the platform's copy stops working (Windows Hello PIN reset, TPM cleared, fingerprints changed, a new computer, the data directory copied to another platform) it honestly reports "unavailable", and the master password works.
- Shown only while the master password is on; Linux has none.

### 11.2 The platform's copy

When turning it on the vault creates a random 32-byte `S` and hands it to the platform; `QK = HKDF-SHA256(S, salt = quick-unlock-salt, info = "VelaShell master password quick unlock key v1")`,
record = `H` ‖ wrap id (= the first 64 bits of a domain-separated SHA-256(`H` ‖ quick-unlock-salt)) ‖ nonce ‖ tag ‖ GCM(QK, DEK), with the same associated data as §3. `S` is 256 random bits, so HKDF rather than Argon2id.

| Platform | How it is kept | When unlocking |
| --- | --- | --- |
| Windows | An RSA-2048 private key for the current user in the Microsoft Passport Key Storage Provider (Windows Hello's NGC keys), named `<SID>//VelaShell/QuickUnlock/<id>`; `S` is encrypted with its public key (PKCS#1 v1.5) and the ciphertext (256 bytes) goes into the header's `quick-unlock-blob` | `NCryptDecrypt` makes the system show Windows Hello (face / fingerprint / PIN); the private key stays in the TPM (a TPM 2.0 is required, see below); the owner window goes to the system prompt through the `HWND Handle` property and the explanation through `Use Context` |
| macOS | `S` is kept as a generic password in the data protection keychain (service `com.velashell.quick-unlock`, account = id) with access control `kSecAccessControlBiometryCurrentSet` and `WhenUnlockedThisDeviceOnly`; no blob in the header | `SecItemCopyMatching` (with `kSecUseOperationPrompt`) makes the system show Touch ID; the access control is enforced by the Secure Enclave |

- **Windows requires a usable TPM 2.0** (`Tbsi_GetDeviceInfo` reports a device of version 2.0; otherwise the settings page states why and does not offer to turn it on). With a TPM, Windows Hello keeps the private key in it and the TPM limits PIN guesses;
  without one it falls back to a software key, and the PIN can be enumerated offline from a disk image (public tools exist). Guessing the PIN would open `S`, so quick unlock would turn "guess the master password (Argon2id)" into "guess a few PIN digits".
  There is no way to check each key: the Passport provider's `Impl Type` is "hardware | software" (0x3), and asking a Hello key for `Impl Type` returns `NTE_NOT_SUPPORTED` (measured on a real Windows 11 machine on 2026-12-02),
  so the check can only be "is there a TPM 2.0"; the rare case of a TPM being present while Hello still uses software (a container created while the TPM was unusable, and the like) is not caught.
- **Windows requires a verification on every decrypt** (found on a real device on 2026-12-02): by default the Passport provider reuses the most recent verification (the PIN cache), so after the PIN typed when turning quick unlock on, every lock was undone silently. The key now gets `PinCacheIsGestureRequired = 1` before `NCryptFinalizeKey` (persisted with the key; setting it afterwards does not persist — reopening reads 0 again); before each decrypt it is set again on the handle and `PinCacheClear` clears this process's cache, for keys created before the fix (turning quick unlock off and on replaces such a key).
  The lock screen also no longer starts the prompt at the moment of a fresh lock (manual / idle / system lock); it waits until the window next comes to the front or the button is clicked. At start-up it still starts right away.
- `BiometryCurrentSet` rather than `UserPresence`: the latter allows falling back to the Mac login password, which would let anyone who knows the login password bypass the master password (§2 exists precisely to cover "the keychain leaks together with the login password"). Adding / removing fingerprints invalidates the item.
- **The macOS signing prerequisite**: the data protection keychain requires the app to carry a keychain access group entitlement (Developer ID signing + entitlements). Release builds are currently ad-hoc signed (`codesign --sign -` in `release.yml`),
  and the system answers `errSecMissingEntitlement` (-34018). Availability is checked first with `LAContext canEvaluatePolicy:` (biometrics), then by writing a probe item without access control to the data protection keychain (no prompt);
  if that fails the settings page states why and does not offer to turn it on.
- The id (32 lowercase hex characters) and the salt are new each time it is turned on; turning it on again deletes the old system key, and the old record is cleaned up as "wrap id does not match the current header".

### 11.3 Header lines

`quick-unlock=windows-hello|touch-id`, `quick-unlock-salt=` (16 bytes, base64), `quick-unlock-id=`, `quick-unlock-blob=` (Windows only). None are secret.
**If these lines are broken quick unlock is simply treated as off** (`QuickUnlock = null`) instead of making the whole header unreadable — that would lock out the master password too; the matching `H` record then becomes a leftover and is cleaned up at the next master-password unlock.
Changing the master password, rehashing and setting a new master password after recovery all carry this registration over (like the recovery salt), so quick unlock keeps working.

### 11.4 Flows

- **Turning on** (Settings → General → Privacy & Security → **Quick unlock** → **Turn on**, entering the current master password): check the master password (unwrap every wrapping, the same `CollectWithPassword` as changing; a new way in should be opened by someone who knows the master password)
  → register `S` with the platform → **read it back and compare byte for byte** (the same rule as "write new, read back and compare" for storage; this is why the system asks the user to verify once or twice while setting it up) → the same three steps as changing:
  ① add the `H` record to every slot (first dropping leftovers whose wrap id does not match the current header, so as not to hit the eight-record cap; a key stored in plain gets its master password record at the same time) ② swap the header atomically ③ remove the old registration's record.
  If ① or ② fails the original bytes are written back and the just-registered system key is deleted. Cancel → `Canceled`; platform unavailable → `QuickUnlockUnavailable` (with the reason); nothing changes.
- **Unlocking**: as soon as the lock screen (or the unlock dialog) appears it starts one system verification (the lock screen waits until the window is in front); if cancelled the lock screen stays, where **Unlock with Windows Hello / Touch ID** tries again, or the master password can be typed. Cancelling, a missing platform copy and bytes that do not unwrap **never count as a wrong try**,
  and quick unlock is **not held back by the back-off after wrong master passwords** (that guards against trying passwords one by one; the platform has its own attempt limits). Like the recovery code it skips the post-unlock cleanup (a key stored in plain needs the master password's KEK to be wrapped),
  but it does not ask for a new master password either. If the kind does not match this platform (a Touch ID registration on Windows), the system is not asked and it reports unavailable straight away.
- **Turning off**: first write a header without the registration (from that moment the `H` record is a leftover), then try to remove that record from every slot and delete the system key; whatever cannot be removed is cleaned at the next master-password unlock.
  It only removes a way in, so it **needs no master password and works while locked** (removing a record is only rewriting bytes; nothing has to be unwrapped).
- **Turning the master password off** also deletes the system key (the header and wrapping disappear anyway); **forgetting the master password** does not (like the keychain entries it is left untouched, so renaming the files back also restores quick unlock).
- Audit: `master-password-quick-unlock-enabled` (detail is the kind) / `-disabled`.

### 11.5 Compatibility

- From this version on, unknown kinds in a wrapping are accepted and kept as they are (only not used to unlock), so adding another kind of key later will not make this version treat the whole wrapping as "not a wrapping".
- Downgrading to a version before 2026-12-02: older versions only know `P` / `R`, treat a wrapping containing `H` as "not a wrapping" and take the downgrade path of §8 (no overwrite, a new key, no data lost). Turning quick unlock off in Settings before downgrading avoids this.

### 11.6 Evaluated and not done

- **Encrypting the data itself with the TPM / Secure Enclave**: one TPM RSA operation takes tens to hundreds of milliseconds and accepts only tiny inputs, and the Secure Enclave offers no interface for AES over data;
  the data has to be decrypted into memory in the end anyway, so having the security chip encrypt it would not make it any safer once decrypted. What the security chip should hold is a key that cannot be taken away — which is exactly the shape of quick unlock.
- **Binding the master password to the TPM / Secure Enclave (against offline guessing)**: someone who copies the data directory could indeed no longer guess the master password offline, but an offline attack already has to get past DPAPI (Windows) or the system keychain first;
  the cost is that clearing the TPM, replacing the motherboard or updating firmware breaks the master password record and leaves only the recovery code (which could then no longer be skipped), the TPM's anti-hammering lockout also locks out the user, and the three platforms differ, with Linux needing a new dependency. Not done.
- **Switching Touch ID to a Secure Enclave P-256 private key + ECIES wrapping** (the same shape as Windows): every Mac with Touch ID has a Secure Enclave; data protection keychain items are already encrypted with class keys it holds,
  and the biometric access control is evaluated inside it; after verification both approaches hand the plaintext back to the process, and they differ only when the keychain's access control is bypassed, which already means crossing a system boundary. Not done.

### 11.7 Tests

`MasterPasswordQuickUnlockTests` (fake platform): after turning it on the next start unlocks with quick unlock, and the master password and recovery code still work; a wrong master password registers nothing; cancelling during read-back leaves nothing behind; an unavailable platform says why; a failure halfway writes the original back and deletes the registration;
turning it on again replaces the old registration; it keeps working after changing the master password and after setting a new one following recovery; turning the master password off deletes the system key; cancelling does not count as a wrong try and the master-password back-off does not block quick unlock; a missing system key / different bytes report unavailable, do not count, and the master password still works;
a kind mismatch never asks the system; turning off while locked and with unwritable entries still swaps the header, and leftovers are cleaned at the next master-password unlock; the header round trip, broken quick-unlock lines not affecting the master password, and the wrapping keeping unknown kinds.
`MasterPasswordDialogUiTests` gains 4 cases (back to the master password after a cancel, the unavailable message, the enabling step asks for the current master password, the unlock dialog starts one verification when it opens).
`WindowsHelloQuickUnlockTests` calls the real TPM check and availability check on Windows (no prompt; without a TPM it must report unavailable and give the reason).
⚠️ The real Windows Hello and Touch ID paths (the NCrypt / Security.framework / LocalAuthentication P/Invoke) are only compiled, not verified on real devices; macOS also needs the signing issue (11.2) solved first.
