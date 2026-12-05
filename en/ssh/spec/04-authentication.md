# 04 · Authentication

> Normative basis: RFC 4252 (Authentication Protocol); RFC 4256 (keyboard-interactive);
> RFC 8332 (rsa-sha2-*); RFC 8308 (Extension Negotiation / `server-sig-algs`);
> RFC 4462 (GSS-API); OpenSSH `PROTOCOL.certkeys`, `PROTOCOL.agent`.
>
> Implementation: `Auth/` (L7).
>
> **The two most important sections in this file are §3.3 (partial success) and §6 (keyboard-interactive).**
> Together they decide whether 2FA / OTP works at all — and that is one of the top reasons we decided to write the SSH library ourselves.
>
> 中文：[`../../../zh/ssh/spec/04-authentication.md`](../../../zh/ssh/spec/04-authentication.md)

---

## 1 Overview

```mermaid
sequenceDiagram
    participant C as Client (us)
    participant S as Server

    Note over C,S: KEX complete, encryption established

    C->>S: SSH_MSG_SERVICE_REQUEST "ssh-userauth"
    S->>C: SSH_MSG_SERVICE_ACCEPT "ssh-userauth"

    opt Server supports RFC 8308
        S->>C: SSH_MSG_EXT_INFO (includes server-sig-algs)
    end

    C->>S: USERAUTH_REQUEST · method = "none"
    S->>C: USERAUTH_FAILURE · list of methods that can continue
    Note over C: The purpose of this step is not to authenticate,<br/>but to find out "which methods this machine accepts"

    opt Server has a banner
        S->>C: SSH_MSG_USERAUTH_BANNER
    end

    loop Try methods one by one in the scheduling order of §2
        C->>S: USERAUTH_REQUEST · method = X
        alt Success
            S->>C: USERAUTH_SUCCESS
        else Partial success (§3.3)
            S->>C: USERAUTH_FAILURE · partial_success = true
            Note over C: This step **succeeded**,<br/>but another method is still required
        else Failure
            S->>C: USERAUTH_FAILURE · partial_success = false
        end
    end

    Note over C,S: After SUCCESS enter the ssh-connection service
```

---

## 2 Method scheduling

### 2.1 `none` probe

**Always send a `none` first.** It almost always fails, but the `USERAUTH_FAILURE` carries back
**the list of methods the server is willing to accept** — this is the only way to obtain that list.

〔Note〕`none` may also **succeed** (the server is configured with no authentication). This case must be handled correctly;
do not assume it always fails.

### 2.2 Scheduling rules

〔Decision〕**Try credentials in the order the caller gave them, but filter out methods the server does not accept.**

```
candidates = credentials configured by the caller (ordered)
available  = method list the server gave in the most recent FAILURE

repeat scanning:
    for credential in candidates (every scan starts from the top):
        if credential already tried: skip (each credential is tried at most once, item 4)
        if credential.Method not in available: skip (record "skipped because the server does not accept it"; does not count as tried)
        if credential.Method ≠ publickey and that method has already failed N times: skip (item 3)
        result = try(credential)
        if result == Success: done
        if result == PartialSuccess: refresh "available", end this scan and start over from the top (§3.3)
        if result == Failure: refresh "available", continue
until a scan completes without any PartialSuccess
throw AuthenticationMethodExhausted, with the per-attempt record attached
```

**Four 〔Decision〕s**:

1. **The credential list configured by the caller is everything; no implicit fallback of any kind.**
   Do not automatically read `~/.ssh/id_*`, do not automatically connect to ssh-agent, unless the caller has explicitly added the corresponding credential.

   Rationale: implicit fallback is a real problem in desktop clients — the user selects "password" in the UI,
   yet the library first tries some default private key, so inexplicable failure records appear in the server log;
   on Windows `SSH_AUTH_SOCK` often points to an msys/WSL Unix socket,
   and auto-connecting to the agent hits an exception every time. **To use default keys or the agent, add them to the credential list explicitly**:
   for a private key file, read a signer with `SshPrivateKeyFile.LoadAsync` and wrap it in a `PublicKeyCredential`;
   for the agent, `SshAgentClient.GetCredentialsAsync` returns a list of `PublicKeyCredential`s (one per key).
   A line or two, but it is the caller's explicit decision.

2. **The reason for skipping must be recorded.** The `AuthenticationMethodExhausted` exception
   carries a per-attempt table: which were tried and with what result; which were **not tried because the server does not accept them**.
   Without this table, information like "skipped: publickey" exists only in the log,
   while the user sees "incorrect username or password".

3. **The failure cap applies only to `password` and `keyboard-interactive`**: once a method has failed N times in total
   within one authentication (〔Decision〕N = 3, `SshAuthenticator.MaxFailuresPerMethod`), later credentials of that method
   are not tried; they are recorded as `SkippedNotOffered`, with `Detail` saying the method "has already failed N times in this authentication". When a password answers
   keyboard-interactive (§6.5), the failure counts under `keyboard-interactive`. Retrying these two methods means guessing
   **the same secret** again, and the server usually has its own counter too; hitting the limit gets you temporarily banned.

   〔Decision〕**`publickey` is exempt from this cap.** Each key is a different credential and is tried once.
   It used to fall under "stop after 3 failures" too — with five keys in the agent and the fourth one being right,
   the fourth was never reached and the machine could never be logged into. The total number of public-key attempts is left
   to the server's own `MaxAuthTries`: when it is hit the server disconnects (§9).
   With many keys, put the right one first.

4. **After a partial success, scan again from the top.** A partial success (§3.3) changes the server's list of available methods,
   so credentials that were skipped because their method was "not accepted at the time" **get another chance** under the new list.
   The typical case is `AuthenticationMethods publickey,password`: the server initially offers only `publickey`, so a password
   credential listed earlier is skipped; only after the public-key step passes does the server open up `password`.
   The loop used to make a single pass, that password credential was never revisited, and authentication failed with
   "credentials exhausted" even though the caller had configured both.

   〔Decision〕**A rescan only picks up credentials skipped because their method was not accepted; each credential is actually tried at most once.**
   Credentials already tried — whether the result was partial success, failure, or `SkippedNoMaterial` — are not tried again:
   the same key or the same password does not become right at a different moment, and retrying only burns the server's `MaxAuthTries`.
   Every rescan is triggered by a partial success of a credential not tried before, so the number of scans never exceeds the number
   of credentials. The cost is that one credential may leave several "skipped" entries in the attempt record, one per scan.

〔Decision〕**The only credentials are the library's own: `PasswordCredential`, `PublicKeyCredential`, `KeyboardInteractiveCredential`, `GssApiCredential` (§10).**
`SshCredential` has a `private protected` constructor, so no subclass can be written outside the library — it used to be possible, and such a credential could be put in the list,
but the authenticator did not recognize it and silently skipped it as "no material": a credential that never takes effect, with no hint at all. The `none` probe (§2.1) is sent by the authenticator itself,
and `NoneCredential` is an internal type; it used to be public, and putting it in the list only got it skipped.

### 2.3 Common fields of `USERAUTH_REQUEST`

| # | Type | Field |
| :-: | --- | --- |
| 1 | `byte` | `SSH_MSG_USERAUTH_REQUEST` = 50 |
| 2 | `string` | User name (**UTF-8**) |
| 3 | `string` | Service name, always `"ssh-connection"` |
| 4 | `string` | Method name |
| 5+ | Method-specific | See each section |

〔Note〕**The user name is repeated in every request and must always be the same.**
RFC 4252 §5 allows changing the user name midway, but server behavior is undefined — we **forbid** doing so.

---

## 3 `USERAUTH_FAILURE` and partial success

### 3.1 Field table

| # | Type | Field |
| :-: | --- | --- |
| 1 | `byte` | `SSH_MSG_USERAUTH_FAILURE` = 51 |
| 2 | `name-list` | Authentications that can continue |
| 3 | `boolean` | `partial_success` |

### 3.2 Semantics of the method list

This is **"which methods can be used next"**, not "which methods this machine supports".
It changes as authentication progresses — after a partial success, the list usually shrinks to the one remaining method.

**Every time a `FAILURE` is received, overwrite the old list with the new one** — do not merge, do not keep only the first.

### 3.3 Partial success — the protocol expression of 2FA

> **`partial_success == true` means this authentication step succeeded.**

The server is saying: "You passed this step, but I also require you to pass another method."
This is how multi-factor authentication (publickey + OTP, password + OTP) is expressed in SSH —
**there is no separate "2FA message"**.

**Treating `partial_success = true` as a failure is the most common and most subtle implementation bug in 2FA support.**
The symptom: the user enters the correct password and the correct one-time code, but after the first step the client declares this credential dead,
moves on to try the next one (usually there is none), and finally reports "authentication failed".

Correct handling:

```
On FAILURE(partial_success = true):
    record "method X passed"
    refresh the available method list
    do **not** mark this credential as failed, and do not count it toward the failure count
    go back to the top of the credential list and pick again using the new list (§2.2 item 4)
```

〔Decision〕**After a partial success, the same credential type is allowed to appear again.**
For example, the server requires "publickey twice, with two different keys" — this is a real configuration in high-security environments.
What is allowed is another credential of the same **type**; the same credential is never tried a second time (§2.2 item 4).

### 3.4 Authentication attempt record

Every attempt (skips included) is recorded as one `SshAuthAttempt`; on success the whole table is in `SshAuthenticationResult.Attempts`,
on failure in `SshAuthenticationException.Attempts`:

| Field | Content |
| --- | --- |
| `Method` | Method name |
| `CredentialLabel` | Name the caller gave the credential (e.g. the private key path), **containing no key material** |
| `BridgedCredentialLabel` | When a password credential is bridged onto keyboard-interactive, the label of that original credential; `CredentialLabel` is then that label plus "(via keyboard-interactive)". `null` otherwise |
| `Outcome` | `Success` / `PartialSuccess` / `Failure` / `SkippedNotOffered` / `SkippedNoMaterial` |
| `ServerOfferedAfter` | Method list the server offered after this step |
| `Detail` | The assembled Chinese description (for logs and the diagnostics panel), e.g. "private key file could not be read", "server does not accept this public key"; clues for a rejected certificate are in §4.5. The structured source is `Details` |
| `Details` | A list of `SshAuthDetail`: each is a `Kind` (`SshAuthDetailKind`) plus parameters; kinds and parameters are in the table below |
| `SignatureAlgorithm` | The signature algorithm this `publickey` step used (the retried one after a downgrade); `null` for other methods and for steps skipped before signing |

Its reason to exist is concrete: **so that "this machine requires a one-time code" and "the password was mistyped" can be distinguished in the UI.**

〔Decision〕**A UI builds its own wording from the kinds and parameters in `Details`, and never parses `Detail`.** `Detail` is assembled from
`Details`: the first entry as written, the rest appended in full-width parentheses, with the certificate clues merged into one entry separated
by "；". Parameters are raw values — text from the server or the certificate (the server's own words, Key IDs, principals, algorithm names) is
not sanitized, and the caller sanitizes it before putting it on screen (the host runs it through `PeerText.Sanitize`, the same rule as
`SftpException.ServerMessage`). The zero value `Unknown` means "not classified"; the library never produces it.

| Kind (`SshAuthDetailKind`) | Parameters used |
| --- | --- |
| `ServerAccepts` | `Methods` |
| `MethodNotOffered` | `Methods` |
| `MethodFailureLimit` | `Method`, `Count` |
| `PublicKeyNotAccepted` | — |
| `PasswordChanged` / `PasswordChangeFailed` / `PasswordChangeNotConfigured` | — |
| `NewPasswordRejected` | `Count`, `ServerText` |
| `NewPasswordNotProvided` | — |
| `CredentialFailed` | `Error` |
| `NoUsableSignatureAlgorithm` | `KeyType` |
| `Sha1Fallback` | `Algorithm`, `FallbackAlgorithm` |
| `Sha1Signature` | `Algorithm` |
| `CertificateExpired` / `CertificateNotYetValid` | `KeyId`, `Time` |
| `HostCertificateForLogin` | `KeyId` |
| `PrincipalNotListed` | `Principals`, `UserName` |
| `GssApiUnavailable` / `GssApiExchangeFailed` | `Error` (§10.9) |
| `GssApiServerError` | `ServerText` (§10.9) |
| `GssApiMechanismRefused` / `GssApiProtectionUnavailable` | — (§10.9) |

〔Decision〕**`SkippedNoMaterial` records only problems with the credential itself**: exceptions thrown by the password callback,
the keyboard-interactive response callback, or the signer (local private key, agent, external signer) — including
the library's own exception types, such as an agent refusing to sign.
All of these calls happen while **no request is in flight** (before a request is sent, or after the previous reply has been read),
so skipping the credential and sending the next credential's request cannot misalign replies.

**Everything else propagates as-is and is never treated as a skip**: a dropped connection (wrapped as `ClosedByPeer`),
a malformed server message (wrapped as `ProtocolError`), and exceptions thrown by the banner callback (returned as-is, not classified as a dropped connection; see [08 §2.1](08-failures.md)).
When these happen the request has usually been sent and its reply not yet read. Treating them as a skip would make the
next credential read the previous credential's reply; the server may already have accepted the user while the client
reports "all methods failed". Cancellation (`OperationCanceledException`) is not treated as a skip either: one triggered by the caller's token propagates as-is;
one where neither the caller's token nor the authentication timer fired means the callback itself gave up (the user clicked "Cancel" on a password or one-time-code prompt) —
the connection ends with `Aborted`, after sending `DISCONNECT(AUTH_CANCELLED_BY_USER)` ([08 §2.1](08-failures.md)).

---

## 4 `publickey` (RFC 4252 §7)

### 4.1 Two phases: query first, then sign

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C: Phase 1: only ask "do you accept this public key" (no signature)
    C->>S: USERAUTH_REQUEST · publickey · has_signature=false ‖ alg ‖ pubkey
    alt Server accepts this key
        S->>C: USERAUTH_PK_OK (60) · alg ‖ pubkey
    else Not accepted
        S->>C: USERAUTH_FAILURE
        Note over C: Move straight to the next key, **no need to touch the private key**
    end

    Note over C: Phase 2: actually sign
    C->>S: USERAUTH_REQUEST · publickey · has_signature=true ‖ alg ‖ pubkey ‖ signature
    S->>C: SUCCESS / FAILURE
```

〔Decision〕**When the private key is local and already decrypted, skip phase 1 and sign directly.**
This saves one RTT, at the cost of a wasted signature when the server does not accept the key (a local computation, very cheap).

〔Decision〕**When signing goes through an external party (ssh-agent / PKCS#11 / HSM / KeyVault), phase 1 must be used.**
Rationale: external signing may require the user to press a hardware key, enter a PIN, or go over the network. Bothering the user or issuing a network request
for a key the server does not even accept is unacceptable.

This distinction is expressed by `ISshSigner.IsLocalAndCheap`.

〔Decision〕**`PK_OK` must echo the key we asked about** (RFC 4252 §7: the algorithm name and the public key blob are both taken from the request): a mismatched public key blob is a `ProtocolError` —
we would be signing with a key the server never accepted; besides the algorithm from the request, the key's own type name is also accepted (an `rsa-sha2-256` request echoed as `ssh-rsa`),
since it names the same key, and the signature algorithm stays the one we chose. 〔History〕Early versions did not look at the echo at all.

〔Decision〕**When the server answers a probe with `SUCCESS` outright (non-compliant, but some implementations do), authentication is complete**: nothing more is signed and no further credential is tried —
RFC 4252 §5.1 says authentication requests after success are ignored. 〔History〕Early versions recorded it as "this public key is not accepted" and sent the next request, waiting until the authentication timeout.

〔Decision〕**When the key is held in ssh-agent, bind the session with the agent before signing** (`session-bind@openssh.com`, `is_forwarding = false`,
`07-forwarding.md` §7.4). The agent relies on it to enforce the destination constraints that `ssh-add -h` puts on a key — without the binding, the real OpenSSH agent
refuses to sign with a constrained key. The binding is sent only once per agent connection (and only when a signature is actually needed: a key that failed the query does not need it);
when the agent does not support binding, signing goes ahead as usual, and this step on its own never makes authentication fail. The same binding is required when a certificate signer is backed by a key in the agent.

### 4.2 Request fields

| # | Type | Field |
| :-: | --- | --- |
| 1–4 | | Common (§2.3), method name `"publickey"` |
| 5 | `boolean` | `has_signature` |
| 6 | `string` | Public key algorithm name |
| 7 | `string` | Public key blob |
| 8 | `string` | Signature (only when `has_signature = true`) |

### 4.3 Signature input — must be byte-exact

The signed data is:

```
string    session_id          ← §03 4.3, not the current H
byte      SSH_MSG_USERAUTH_REQUEST (50)
string    user name
string    "ssh-connection"
string    "publickey"
boolean   TRUE
string    public key algorithm name
string    public key blob
```

**Three key points**:

1. The first item is `session_id` (the `H` of the **first** KEX), **encoded as a `string`** (with a 4-byte length prefix).
2. From the second item on, the content is **byte-for-byte identical** to the `USERAUTH_REQUEST` message actually sent.
   The most robust implementation is therefore: **build the request message payload first, then prepend
   `string session_id`, and hand the whole thing to the signer** — rather than assembling it separately in two places.
   Assembling it in two places is the sole cause of errors here.
3. `boolean TRUE` must be sent as `0x01`.

### 4.4 RSA signature algorithm selection (RFC 8332)

`ssh-rsa` uses SHA-1 and is widely deprecated. `rsa-sha2-256` / `rsa-sha2-512` are the replacements.
The problem: **the same RSA key can be used with three signature algorithms, and the client has no way to know which one the server accepts**
— unless the server sent `server-sig-algs`.

Rules:

| Situation | What we use |
| --- | --- |
| `server-sig-algs` received (§7) | The highest-priority one among those we support (`rsa-sha2-512` > `rsa-sha2-256` > `ssh-rsa`) |
| `server-sig-algs` received, but it lists none we can use | 〔Decision〕Still use our own first preference (`rsa-sha2-512`). Servers with incomplete announcements do exist, and a wrong guess costs only one extra round trip |
| `server-sig-algs` not received | 〔Decision〕Try `rsa-sha2-512` first; if it is refused (the probe or the signed request gets `FAILURE`), **downgrade and retry once** with `ssh-rsa` (only if the caller permits SHA-1; a certificate likewise drops to `ssh-rsa-cert-v01@openssh.com`) |

〔Decision〕**Downgrade is off by default** (`AllowSha1RsaSignatures = false`).
Rationale: unconditional downgrade hands back the gains of Terrapin-style downgrade attacks.
Those who need to connect to old servers turn it on explicitly — and the ones that need it most are exactly the old servers that send no `server-sig-algs`, which is why the retry in the table's third row is indispensable.
When the retry happens, the attempt record (`SshAuthAttempt.Detail`) says "`rsa-sha2-512` was refused, downgraded to `ssh-rsa` (SHA-1) and retried", structured as `Sha1Fallback` (§3.4).
〔Decision〕**Every `publickey` step records the signature algorithm it used in `SshAuthAttempt.SignatureAlgorithm`**; when SHA-1 `ssh-rsa` is picked directly without a downgrade
(it is the only usable one in `server-sig-algs`, or the only one the key can produce), `Detail` also says "SHA-1 signature used" (`Sha1Signature`).
When only the disabled SHA-1 `ssh-rsa` is left and no algorithm can be picked, the credential is skipped as "a problem with the material" (`SkippedNoMaterial`), recorded as `NoUsableSignatureAlgorithm`, and nothing is sent.
〔History〕Early versions recorded it only for the downgrade retry; when SHA-1 was picked directly, the record did not show it.

〔Note〕**Strip the certificate suffix before deciding "is this SHA-1"** (`SshPublicKey.StripCertificateSuffix`).
An RSA certificate (§4.5) has three algorithm names: `rsa-sha2-512-cert-v01@openssh.com`, `rsa-sha2-256-cert-v01@openssh.com`
and `ssh-rsa-cert-v01@openssh.com`. The last one is a SHA-1 signature as well, and with `AllowSha1RsaSignatures = false` it is
filtered out exactly like `ssh-rsa`. Comparing only against the name `ssh-rsa` means that when logging in with an RSA certificate
and the server's `server-sig-algs` lists only `ssh-rsa-cert-v01@openssh.com`, SHA-1 still gets picked — the switch would be meaningless.

〔Decision〕**A certificate is also matched against `server-sig-algs` with the suffix stripped** (names listed with the suffix are accepted as well): `server-sig-algs` lists signature algorithms (RFC 8308 §3.1),
and a certificate's signature algorithm is the one without the suffix. 〔History〕Early versions compared the names as is, so a certificate never matched and always took the first preference —
a server accepting only `rsa-sha2-256` still received 512, and with SHA-1 allowed a server accepting only `ssh-rsa` never got SHA-1.

〔Note〕The type string in the public key blob is **always `"ssh-rsa"`**, independent of the signature algorithm name (§03 5.1).

### 4.5 Certificate authentication (OpenSSH `PROTOCOL.certkeys`)

Certificate authentication is **not** a separate method; it is still `publickey`, except that:

- The algorithm name is something like `ssh-ed25519-cert-v01@openssh.com`;
- The "public key blob" position holds the **entire certificate**;
- **The signature is still produced by the corresponding private key**; the certificate is merely the CA's endorsement.

The implementation therefore fully reuses the path of §4.1–§4.4, with just one extra task:
pairing the certificate file with the private key. 〔Decision〕**The caller does the pairing explicitly**: `OpenSshCertificate.LoadAsync` reads the certificate,
`SshCertificateSigner.Create(certificate, private key signer)` combines the two into one signer, which is then wrapped in a `PublicKeyCredential`.
`Create` checks on the spot that the certificate and the private key belong together and fails immediately on a mismatch — otherwise the only symptom
is the server's `Permission denied`, indistinguishable from "CA not trusted" or "principal mismatch". The library **does not** look for a matching
`id_*-cert.pub` next to the private key, consistent with §2.2 item 1: it does not read files the caller did not name.
By default the private key signer passed in belongs to the combined signer and is disposed (zeroed) with it; pass `ownsSigner: false` when the same private key is still used on its own or with another certificate.
`InMemorySshSigner.FromRsa` / `FromEcdsa` do the same for the `RSA` / `ECDsa` passed in (`ownsKey`), and `SshAgentClient.FromStream` for the stream (`ownsStream`).

〔Decision〕**The client does not validate the validity period of its own certificate.** That is the server's job;
local validation only produces false negatives when clocks are out of sync. 〔Decision〕**When a certificate is rejected, the facts visible locally go into `SshAuthAttempt.Detail`**
— when authentication fails, they are the number-one clue: expired / not yet valid by the local clock (with the Key ID and the time, and the words "by the local clock"), a host certificate,
the login user not among the principals (listing who the certificate was issued to; empty principals mean valid for every user and do not count). This is written only after a rejection; nothing is held back locally.
In `Details` the four clues are `CertificateExpired` / `CertificateNotYetValid` / `HostCertificateForLogin` / `PrincipalNotListed` (§3.4).
A certificate identity in the agent (whose signer can only hand out the blob) is decoded from the blob and checked the same way.
〔History〕Early versions did not look at the certificate, and `Detail` said none of this; saying "your certificate has expired" in the UI meant the caller checking `IsTimeValid` itself.
The validity period is still exposed to the caller through `OpenSshCertificate.ValidBeforeTime` / `IsTimeValid`.
The two properties that convert to a point in time do not throw on values past the year 9999 (same rule as [03 §5.5](03-key-exchange.md)).

**Certificates in the agent.** When `ssh-add` adds `id_*`, it also adds the matching `id_*-cert.pub`,
so the agent's identity list often contains entries of type `*-cert-v01@openssh.com`.

〔Decision〕**Certificates in the agent are listed as certificate identities and can be used for authentication directly.**
`SshAgentClient.ListIdentitiesAsync` parses each identity with `SshPublicKey.Decode` (`Decode` for wire bytes, `Parse` is kept for text), which understands certificate blobs
(`IsCertificate = true`); `GetCredentialsAsync` wraps certificate identities into `publickey` credentials just like plain keys.
The whole certificate is presented, and the signature is still made by the agent with the key inside the certificate — the sign
request carries that certificate's blob, the same one the agent listed.
It (then called `Parse`) used to reject certificates while the listing skipped only a few specific exception types: a single certificate in the agent
made the whole list fail to parse, and agent authentication, agent forwarding, and automatic key loading all broke at once.

〔Decision〕**An identity that cannot be parsed skips only that entry.** A malformed certificate or a certificate type this library
does not support (the key inside a certificate must be Ed25519, ECDSA P-256/384/521, or RSA; FIDO `sk-*` and `ssh-dss` are not
supported) is skipped just like an unrecognized plain key (`ssh-dss`, vendor-specific types; plain FIDO `sk-*` keys are recognized, see §4.7) — failing on one entry would
make the whole agent unusable.

〔Note〕**For RSA certificates, the sign request's flags are set from the algorithm name with the certificate suffix stripped** (`SshAgentClient.SignAsync`).
In the agent protocol, which SHA-2 an RSA signature uses is expressed by the `SSH_AGENT_RSA_SHA2_256` / `SSH_AGENT_RSA_SHA2_512` flags;
no flag means SHA-1. A certificate's algorithm name is `rsa-sha2-512-cert-v01@openssh.com`; compared directly against `rsa-sha2-512`
it does not match, the flag stays empty, and the agent produces a SHA-1 `ssh-rsa` signature — which contradicts the algorithm declared
in the request, and is exactly the kind §4.4 disables by default.

〔Decision〕**The algorithm name in the signature the agent returns is checked**: if it differs from the one requested (with the certificate suffix stripped), the signature is not handed on; an `SshAgentException` (`Unsupported`, kind `SignatureAlgorithmMismatch`, with the two algorithm names in `RequestedAlgorithm` / `SignedAlgorithm`, the latter from the agent and unsanitized) is thrown,
and the credential is skipped as "a problem with the material" (§3.4). An old agent that does not understand the SHA-2 flags still returns an `ssh-rsa` signature: it used to be handed on as-is,
the authenticator sent it to the server as `rsa-sha2-512`, the user saw only Permission denied, and the intent of `AllowSha1RsaSignatures = false` was quietly bypassed.

〔Decision〕**A certificate's fingerprint is the fingerprint of the key inside it** (`SshPublicKey.Sha256Fingerprint` / `Md5Fingerprint`),
matching what `ssh-keygen -l` shows for a certificate. Hashing the whole certificate blob would change the fingerprint on every re-signing,
while what users compare against is always the key. So the plain identity and the certificate identity of the same key show the same
fingerprint in the list, and that is correct.

### 4.6 Private key files

Key loading reads up to 1 MiB from the open file and probes one additional byte to detect overflow. An oversized private key raises `KeyFormatInvalid`. Direct text input is limited to 1,048,576 UTF-16 code units.

Local private keys are read by `SshPrivateKeyFile.LoadAsync` / `Parse`, which recognizes the format from the file header. Supported key
types are Ed25519, RSA, and ECDSA P-256/384/521. 〔Decision〕An ECDSA curve is **recognized by the curve itself (its OID)**, not by its size: PKCS#8 / SEC1 can carry any curve,
and secp256k1 and brainpoolP256r1 are 256-bit too — they used to be labelled `nistp256` and handed to the server, the signature failed to verify, and the only symptom was "this public key is not accepted".
Curves other than the three NIST ones are reported as `Unsupported`.

| Format | File header | Encryption | Decoded by |
| --- | --- | --- | --- |
| OpenSSH (`openssh-key-v1`, the `ssh-keygen` default since OpenSSH 7.8) | `BEGIN OPENSSH PRIVATE KEY` | None; or `bcrypt` KDF + `aes{128,192,256}-ctr`, `aes{128,192,256}-cbc`, `aes{128,256}-gcm@openssh.com`, `chacha20-poly1305@openssh.com` | This library |
| PuTTY `.ppk` v2 / v3 | `PuTTY-User-Key-File-2` / `-3` | None; or `aes256-cbc` (v2 derives with SHA-1, v3 with Argon2id) | This library |
| PKCS#8 | `BEGIN PRIVATE KEY` / `BEGIN ENCRYPTED PRIVATE KEY` | None; or PKCS#8's own passphrase encryption | Decrypted with BouncyCastle; RSA / ECDSA imported with the BCL, Ed25519 (RFC 8410) has its seed extracted by this library |
| PKCS#1 RSA / SEC1 EC, unencrypted | `BEGIN RSA PRIVATE KEY` / `BEGIN EC PRIVATE KEY` | None | BCL |
| Legacy encrypted PEM | Header of the previous row + `Proc-Type: 4,ENCRYPTED` | Passphrase derived with a single MD5 + 3DES / AES-CBC | **Refused** (see below) |

〔Decision〕**Only the modern formats in the table above are supported; legacy encrypted PEM is intentionally not implemented.**
It was the `ssh-keygen` default for passphrase-protected keys before OpenSSH 7.8 (`ssh-keygen -m PEM` still writes it today):
the passphrase becomes the key after a single MD5 pass, with no iterations and no tunable cost, often paired with 3DES. Carrying
that weak format in a security library is not worth it, and converting takes one command. When encountered, an `SshPrivateKeyException`
is thrown **before any passphrase is asked for**, stating clearly that the format is not supported and how to convert:
`ssh-keygen -p -f <private key file>` changes the passphrase once (old and new may be the same) and rewrites the file as `openssh-key-v1`.

〔Decision〕**This exception has `NeedsPassphrase = false`.** `NeedsPassphrase = true` means "the passphrase is missing or wrong, asking again
helps", and the UI relies on it to decide whether to show the input box again; for an unsupported format no number of prompts helps.
Such files used to be handed to the BCL, which did not recognize them, yet the verdict was reported as "the passphrase is probably wrong"
with `NeedsPassphrase = true` — the user kept re-entering the correct passphrase and the UI kept prompting again.

〔Decision〕**Two integrity checks for `.ppk`**:
① `Private-MAC` is mandatory in v2 / v3, and a missing one is reported as `KeyFormatInvalid` — the check used to be skipped entirely when it was missing, so deleting that line let the public part
(RSA's n and e, ECDSA's curve and point all come from there) be altered undetected, and a wrong passphrase could not be detected either;
② the public key derived from the private part must be the same key as `Public-Lines`, otherwise `KeyFormatInvalid` — the MAC key of an unencrypted `.ppk` is public,
so after altering the public part the MAC can simply be recomputed and still match; without this check the result is "not the key you think it is", and the only symptom is the server saying "this public key is not accepted".

〔Decision〕**The structure of a `.ppk` is checked before the passphrase is derived**: `Private-MAC` is present with the right length (20 bytes of HMAC-SHA-1 in v2, 32 bytes of HMAC-SHA-256 in v3),
the file has every line that `Public-Lines` / `Private-Lines` announce, and an encrypted private part is a multiple of 16 bytes —— if any of these fails it is `KeyFormatInvalid` on the spot, without running Argon2 first.
Such gaps mean the file is incomplete (most often the last lines were lost in copy and paste) and have nothing to do with the passphrase. 〔History〕This used to be found only at the MAC, after derivation: a truncated encrypted `.ppk` first cost one
Argon2 run (v3 parameters can be heavy, and on CI a case that truncates at every position went past 30 seconds), and the error then said "the passphrase is probably wrong", making people re-enter the correct passphrase again and again.

〔Decision〕**The Ed25519 private key in a `.ppk` is the 32-byte seed at fixed length (the RFC 8032 private key, bytes as is), not an mpint**: no leading zero is added when the first byte is ≥ 0x80.
The basis is real `puttygen` (0.83) output — every one of 80 keys was 32 bytes, 47 of them with a first byte ≥ 0x80; samples are kept in the tests together with the public keys exported by `ssh-keygen -y`.
Files written by mpint rules (one leading zero, or shorter than 32 bytes with leading zeros dropped) are accepted too and normalized to 32 bytes; a misreading is caught on the spot by check ② above.
〔History〕Early versions read it as an mpint: files whose first byte was ≥ 0x80 (about half) were rejected as "negative mpint" and could not be loaded at all. The test cases back then were all `.ppk` files assembled on the same understanding, so the shared mistake could not show up.

〔Decision〕**`openssh-key-v1` is checked for internal consistency too**, and any mismatch is `KeyFormatInvalid`:
① the plaintext public section at the head of the file must be the same key as the one derived from the private part (it used to be discarded unread — yet `ssh-keygen -y` and agents list that public section);
② an Ed25519 private section carries the public key twice (on its own, and after the seed), and the seed yields a third copy; all three must be identical;
③ an ECDSA key type and curve name must agree (`ecdsa-sha2-nistp256` goes with `nistp256`);
④ an RSA `n` must be exactly `p·q` (with p and q both greater than 1). A broken file's only symptom used to be "the server does not accept this public key".

〔Decision〕**Reading the public key without a passphrase: `SshPrivateKeyFile.TryReadPublicKey(pem, out key)`.** The public section of `openssh-key-v1` and the
`Public-Lines` of a `.ppk` are plaintext to begin with, so they can be read even when the private key is encrypted; for unencrypted PKCS#1 / SEC1 / PKCS#8 the public key is derived from the private key.
Encrypted PKCS#8 and legacy encrypted PEM do not carry the public key in the clear, so the method returns `false`; an unrecognized format or an incomplete file also just returns `false` and does not throw.
The plaintext copy has **not** been checked against the private key (that needs decryption first), so it is only for showing a fingerprint or writing a `.pub`; authentication uses the key that `Parse` / `LoadAsync`
decrypts, which is where the checks above happen. The use case is importing a file that has a private key but no `.pub` — a PuTTY user usually has just one `.ppk`.

〔Decision〕**The KDF iteration count of an encrypted PKCS#8 key is capped at ten million** (PBKDF2 under PBES2, and PBES1 / PKCS#12 PBE); it is read from the DER and checked before handing the key to the BCL,
and a larger count is reported as `KeyFormatInvalid`. The count comes from the file, and **.NET sets no limit when importing encrypted PKCS#8** (3 million iterations import fine in testing): a file altered to `int.MaxValue`
runs for about five minutes at roughly seven million iterations per second, synchronously and uncancellably. Common values are OpenSSL's 2048 and OWASP's recommended 600,000.
〔Decision〕**An encrypted PKCS#8 key is decrypted once** (BouncyCastle recovers the plaintext PrivateKeyInfo inside): a failed padding check means a wrong passphrase (`KeyPassphraseIncorrect`);
once decrypted, **dispatch is by the algorithm identifier in the PrivateKeyInfo** — RSA and ECDSA on the NIST curves are imported by the BCL, Ed25519 is covered by the next item, and Ed448 / DSA / other curves are reported as `Unsupported`
(`NeedsPassphrase = false`, naming the key type). A plaintext PKCS#8 key is dispatched the same way.
〔Decision〕**Ed25519 in PKCS#8 is read per RFC 8410 §7** (the BCL cannot import such a key): `privateKey` wraps one more layer, `CurvePrivateKey` (an OCTET STRING),
holding the 32-byte seed; it is read as BER (required by RFC 5958; RFC 8410 Appendix A has an indefinite-length example), and attributes `[0]` and later extension fields are skipped.
When a v2 key carries a public key `[1]`, **it is checked to be the one the seed derives**, and a mismatch is `KeyFormatInvalid` (the same rule as for `openssh-key-v1` and `.ppk` above) —
a real `ssh-keygen` still reads the two incorrect examples in RFC 8410 Appendix A (a public key one byte short) and hands out the public key written in the file. A seed that is not 32 bytes is likewise `KeyFormatInvalid`.
〔History〕It used to be reported as `Unsupported` across the board, and the encrypted form was reported as "wrong passphrase" even earlier (see below).
〔History〕An encrypted PKCS#8 key does not reveal its key type, so early versions handed it to the BCL as RSA, then as ECDSA, running the whole KDF on each attempt, and reported "the passphrase is probably wrong" when both failed —
with an Ed25519 / DSA key inside, the passphrase was in fact right and the UI kept asking for it again. Encryption schemes BouncyCastle does not know still take that old path:
when the ciphertext is at most 320 bytes ECDSA is tried first (an elliptic-curve key, even P-521 with its public key, is under 260 bytes; the smallest 512-bit RSA key is over 340).

〔Decision〕**A private key file is foreign input, and anything that cannot be understood is an `SshPrivateKeyException` (`KeyFormatInvalid`)**, whatever the format and wherever the error is:
truncation (a copy and paste lost the last line, with the base64 breaking exactly on a 4-character boundary), malformed fields (a `.ppk` with `Public-Lines: abc`, an RSA key whose p or q is 1).
The original exception is kept as the inner one. Likewise, **a malformed reply from the agent** (a truncated identity list or signature) is an `SshAgentException` (`ProtocolError`, kind `MalformedReply`).
Internal exceptions from the parsing layer, or BCL ones such as `FormatException` / `DivideByZeroException`, used to leak out as they were — callers only catch these two exception types, so they went all the way to the UI.

〔Decision〕**Writing a private key file: `SshPrivateKeyFile.Format(key, passphrase, comment, kdfRounds)`, which writes `openssh-key-v1` only**
(the `ssh-keygen` default today, usable as is anywhere else). With a passphrase it uses the `bcrypt` KDF (a 16-byte random salt, 16 rounds by default, as `ssh-keygen` does) + `aes256-ctr`;
without one both the cipher and the KDF are `none`. The private section starts with two identical random check words, and the field order is the same one the reading side uses (Ed25519 is public key ‖ (seed ‖ public key);
RSA is n, e, d, iqmp, p, q; ECDSA is curve name, public point, d), followed by the comment and padded to the block size (16 when encrypting, 8 otherwise) with 1, 2, 3…;
the body is wrapped at 70 columns with `\n` line breaks. The plaintext private section, the derived key material and the exported RSA / ECDSA private parameters are all zeroed after use. File permissions (0600 on Unix) are the caller's business.
New keys come from `InMemorySshSigner.GenerateEd25519()` / `GenerateEcdsa(256 | 384 | 521)` / `GenerateRsa(bits)` (2048–16384, a multiple of 8, 3072 by default).
Only a real tool decides whether it is right: the tests have a real `ssh-keygen -y` read the files this library writes (with and without a passphrase), and the exported public key must match this library's byte for byte —
with the padding starting at the wrong value, this library still reads its own output back.
〔History〕The library used to read only, not write; the host had its own hand-written container that could only write **unencrypted** private keys, and did not zero the private parameters it exported.

### 4.7 FIDO / U2F security keys (through the agent)

> Basis: OpenSSH `PROTOCOL.u2f`.

Keys generated by `ssh-keygen -t ed25519-sk` / `ecdsa-sk` on hardware such as a YubiKey: the private key never leaves the hardware, and every signature needs a touch —— malware on the computer cannot steal the key.

| Type | Public key blob |
| --- | --- |
| `sk-ssh-ed25519@openssh.com` | `string` type ‖ `string` public key (32 bytes) ‖ `string` application |
| `sk-ecdsa-sha2-nistp256@openssh.com` | `string` type ‖ `string` curve name (`nistp256`) ‖ `string` public point (65-byte uncompressed point, must be on the curve) ‖ `string` application |

`SshPublicKey` recognizes both (`IsSecurityKey`, `SecurityKeyApplication`; the signature algorithm name is the type name), so **security keys in the agent are listed and
can be presented as credentials**: the sign request goes to the agent (no flags), the agent has the hardware sign and the user touch it, and the signature is handed to the server as-is. Forwarding works as usual.

〔Decision〕**Phase one goes through the agent only**: talking to the hardware directly (Windows `webauthn.dll`, libfido2), with its PIN and touch interaction, is a separate step.

〔Decision〕**This library does not verify security-key signatures** (`VerifySignature` is always false for them): the client has no use for it —— the server verifies; and with no hardware implementation at hand to check against,
an implementation could only vouch for itself. Security keys as host keys, and security-key certificates (`sk-*-cert-v01@openssh.com`), are not supported.

〔Verified〕For both public key types this library produces, a real `ssh-keygen -lf` reads them, labels them `ED25519-SK` / `ECDSA-SK`, and the fingerprints match.

### 4.8 Keys in the system key store (Windows CNG)

In environments with company-issued smart cards, or compliance rules that keep private keys off disk, keys live in a key store and cannot be exported. `CngSshSigner.Open(name, provider, options)` opens a named key in a Windows CNG
key store as a signer: **the private key is not exported; the key store does the signing**.

| Key store | `CngProvider` |
| --- | --- |
| Software key store (default) | `MicrosoftSoftwareKeyStorageProvider` |
| TPM | `MicrosoftPlatformCryptoProvider` |
| Smart card | `MicrosoftSmartCardKeyStorageProvider` (or the card vendor's KSP) |

RSA (`rsa-sha2-512` / `-256`) and ECDSA P-256 / P-384 / P-521 are supported; CNG has no Ed25519.

〔Decision〕**`IsLocalAndCheap` is false**: a TPM signature takes a hundred milliseconds or more, and a smart card may ask for a PIN or a confirmation —— so the authenticator first asks the server whether it accepts the key (§4.1 phase one) before signing;
signing runs on the thread pool and does not block the caller's thread. Since the private key cannot be exported, the key cannot be added to an agent either.

〔Decision〕**Fail immediately when it cannot be opened**: not found or no permission is `KeyFileUnreadable`; a key that cannot sign (ECDH) or an unknown algorithm is `Unsupported`.

PKCS#11 tokens and the macOS Secure Enclave are not part of this step (the `ISshSigner` extension point stays, and users can implement their own).

〔Verified〕**Non-exportable** RSA and ECDSA keys created on the fly in the current user's software key store produce signatures that verify with the public key; against a real sshd, with the public key temporarily added to `authorized_keys`, login works with only that key.

---

## 5 `password` (RFC 4252 §8)

| # | Type | Field |
| :-: | --- | --- |
| 1–4 | | Common, method name `"password"` |
| 5 | `boolean` | `FALSE` (`TRUE` when changing password) |
| 6 | `string` | Password (**UTF-8**) |

### 5.1 Password change request

The server may reply with `SSH_MSG_USERAUTH_PASSWD_CHANGEREQ` (**60**, a method-specific number):

| # | Type | Field |
| :-: | --- | --- |
| 1 | `byte` | 60 |
| 2 | `string` | Prompt text (UTF-8) |
| 3 | `string` | Language tag (ignored) |

〔Decision〕**With a new-password callback configured the password is changed; without one the reason is spelled out.** `PasswordCredential.NewPasswordProvider`
(`Func<SshPasswordChangeRequest, CancellationToken, ValueTask<string?>>`, `null` by default) is called when this message arrives;
`SshPasswordChangeRequest` carries the server's prompt (as sent; the consumer sanitizes it before putting it on screen) and which attempt this is (`Attempt`, starting at 1).
Once the callback returns a new password, the library sends a change-password request:

| # | Type | Field |
| :-: | --- | --- |
| 1–4 | | Common, method name `"password"` |
| 5 | `boolean` | `TRUE` |
| 6 | `string` | Old password (this credential's password) |
| 7 | `string` | New password |

The server's replies (RFC 4252 §8): success = changed, and signed in; `FAILURE` with partial = changed, more authentication needed;
`FAILURE` without partial = **not changed** (password change unsupported, or the old password is wrong); another `PASSWD_CHANGEREQ` = the new password was not accepted (too simple, and so on),
so the callback is asked again with `Attempt` incremented, **at most `PasswordCredential.MaxNewPasswordAttempts` (3) times**.
No callback, the callback returning `null` (not changing it this time), not changed, or out of attempts are each recorded as one failure of that password credential, with `Detail` saying which
(in `Details`, respectively `PasswordChangeNotConfigured`, `NewPasswordNotProvided`, `PasswordChangeFailed` and `NewPasswordRejected`; a successful change is `PasswordChanged`);
when the methods run out the reason is `PasswordExpired` (not the generic "methods exhausted"). A callback throwing `OperationCanceledException` is treated like the keyboard-interactive callback (`Aborted`).

〔Decision〕**The protocol has no "type it again" step**: a mistyped new password becomes the account's password as is. So having the user enter it twice and comparing is the UI's job;
the library sends exactly the one it is given. Once changed, the password the consumer has saved is stale, and whether to update it is the consumer's call.

Rationale: password expiry is very common in enterprise environments, and "the client simply disconnects without saying why"
is the kind of failure users find hardest to recover from on their own; changing it on the spot saves a trip to the administrator or to another client.
〔History〕Early versions only recognized this message without implementing the password-change flow, and the request's "change password" flag was always sent as `FALSE`.
OpenSSH's `sshd` never sends this message (expired passwords go through PAM's keyboard-interactive), so the test server plays out the four replies of RFC 4252 §8.

### 5.2 Security requirements

- The password **must** be encoded as UTF-8, and **must not** undergo any normalization (NFC/NFKC) —
  the server compares whatever it receives.
- The password's lifetime in memory should be as short as possible; `ZeroMemory` it after use.
  〔Decision〕The credential interface accepts `Func<CancellationToken, ValueTask<...>>` rather than `string`,
  so the caller can decrypt and retrieve it only when actually needed.
- 〔Decision〕**The same goes for private-key passphrases**: besides the overloads taking `string`, `SshPrivateKeyFile.Parse` / `LoadAsync` have overloads taking `ReadOnlySpan<char>` /
  `ReadOnlyMemory<char>` — the passphrase can live in the caller's own `char[]` and be cleared by the caller afterwards (a `string` is immutable and cannot be cleared).
  Every intermediate copy the library derives from the passphrase (UTF-8 bytes, the derived key and IV, the decrypted private section) is zeroed.
  **The cancellation token reaches the passphrase KDF**: `bcrypt_pbkdf` checks it every round, Argon2 and PBKDF2 check it before starting; cancellation throws `OperationCanceledException`
  and is not wrapped as "private key format invalid". 〔History〕Early versions used `LoadAsync`'s token only for reading the file, so a high-round key could not be stopped once the KDF started.
  〔Not implemented〕The private key text itself still comes in as a `string` (the parsers of every format work on `string`) — the contents of an unencrypted key file cannot be cleared; that is the current boundary.
- Writing the password into any log or `IPacketTap` is **forbidden** (General §5.5).

---

## 6 `keyboard-interactive` (RFC 4256) — where 2FA / OTP lands

> **This is one of the top reasons for writing the SSH library ourselves.** Google Authenticator, Duo,
> and RSA SecurID on bastion hosts all go through this path.

### 6.1 Request

| # | Type | Field |
| :-: | --- | --- |
| 1–4 | | Common, method name `"keyboard-interactive"` |
| 5 | `string` | Language tag, 〔Decision〕send an empty string |
| 6 | `string` | Submethods hint, 〔Decision〕send an empty string (let the server choose) |

### 6.2 `SSH_MSG_USERAUTH_INFO_REQUEST` (60, method-specific)

| # | Type | Field |
| :-: | --- | --- |
| 1 | `byte` | 60 |
| 2 | `string` | `name` — dialog title (UTF-8, may be empty) |
| 3 | `string` | `instruction` — instruction text (UTF-8, may be empty) |
| 4 | `string` | Language tag (ignored) |
| 5 | `uint32` | `num-prompts` |
| 6 | Repeated `num-prompts` times | `string prompt` (UTF-8) ‖ `boolean echo` |

### 6.3 `SSH_MSG_USERAUTH_INFO_RESPONSE` (61, method-specific)

| # | Type | Field |
| :-: | --- | --- |
| 1 | `byte` | 61 |
| 2 | `uint32` | `num-responses` — **must** equal `num-prompts` in the request |
| 3 | Repeated | `string response` (UTF-8) |

### 6.4 Sequence — may go back and forth for multiple rounds

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Caller's callback
    participant S as Server

    C->>S: USERAUTH_REQUEST · keyboard-interactive
    loop As many rounds as the server wants to ask
        S->>C: INFO_REQUEST (name / instruction / prompts[])
        alt num-prompts == 0
            Note over C: Display only, **do not invoke the callback**, reply with an empty response directly
            C->>S: INFO_RESPONSE (0 entries)
        else
            C->>H: PromptAsync(challenge)
            H-->>C: responses[]
            C->>S: INFO_RESPONSE (one per prompt)
        end
    end
    S->>C: SUCCESS / FAILURE(partial_success?)
```

**Six musts**:

1. **`num-prompts == 0` is legal**, used for display-only information ("please press the button on your hardware token").
   In this case the client **should not** pop up a dialog asking for user input; reply directly with an `INFO_RESPONSE` of 0 entries.
   〔Decision〕But **the `instruction` must be passed to the callback** (as a challenge with `IsInformationalOnly = true`),
   so the UI can display "please press your token" — otherwise the user waits in front of an unresponsive interface.
2. **The number of responses must exactly equal the number of prompts**; one more or one fewer is a protocol error.
3. **Prompts with `echo == false` must be collected as passwords** (not echoed).
   Prompts with `echo == true` are usually a user name or one-off supplementary information.
4. **The number of rounds must be capped** (〔Decision〕**64 rounds**). The server can in theory keep asking forever,
   which is a denial of service against the user's attention.
5. **Cap on prompts per round** (〔Decision〕**32**), **cap on each string's length** (〔Decision〕**4 KiB**).
6. `name` / `instruction` / `prompt` all come from an **unauthenticated peer**
   and are an injection surface. The library passes them to the caller as-is, but **the documentation must state**:
   when displaying these texts, treat them as untrusted content (do not interpret control characters, do not treat them as rich text).

### 6.5 Relationship with password

Many servers enable both `password` and `keyboard-interactive`,
and the latter's only prompt is "Password:".

〔Decision〕**Provide `PasswordCredential.CanAnswerKeyboardInteractive` (default `true`)**:
when `keyboard-interactive` has exactly one prompt and `echo == false`,
answer it automatically with the password, without bothering the caller.

Rationale: this is the actual behavior of the OpenSSH client, and it is what users expect.
But it **must** be possible to turn it off — in a true 2FA scenario, the first prompt may be the one-time code,
and auto-filling the password only wastes an attempt.

〔Decision〕**Within one keyboard-interactive exchange the password is answered at most once**; later rounds (even if they too are a single non-echoed prompt) get empty strings, so the server rejects cleanly and the next credential is tried.
Rationale: the usual PAM two-step flow is a "Password:" round followed by a "Verification code:" round, both a single non-echoed prompt.
Looking only at the shape and not the round would send the password in the second round as well — wasting a failure count, and modules such as pam_radius or Duo
forward that round's answer to a RADIUS server or a third-party service, so the password leaves the target host.

---

## 7 Extension negotiation (RFC 8308)

### 7.1 `SSH_MSG_EXT_INFO` (7)

| # | Type | Field |
| :-: | --- | --- |
| 1 | `byte` | 7 |
| 2 | `uint32` | `nr-extensions` |
| 3 | Repeated | `string name` ‖ `string value` |

**May appear in two positions** (RFC 8308 §2.3):

1. Immediately **after** the first `NEWKEYS`;
2. **Before** `SSH_MSG_USERAUTH_SUCCESS`.

Both positions must be accepted. **Received at any other position → protocol error.**

### 7.2 Extensions we care about

| Extension | Purpose |
| --- | --- |
| `server-sig-algs` | §4.4 — without it the RSA signature algorithm cannot be chosen safely |
| `delay-compression` | 〔Decision〕**Not implemented.** `zlib@openssh.com` uses its own activation rule. After `SSH_MSG_USERAUTH_SUCCESS`, it takes effect independently in each direction that negotiated it (00 §6.5). |
| `no-flow-control` | 〔Decision〕**Not implemented.** Our window management depends on flow control |
| `elevation` | 〔Decision〕**Not implemented** (Windows-server specific) |
| `publickey-hostbound@openssh.com` | 〔Decision〕**Not implemented.** Its purpose is to let the agent's destination constraints be checked on the hops **forwarded onward**; for the first hop, the destination is handed to the agent by the session binding (`07-forwarding.md` §7.4), and this library is always the first hop — when going through jump hosts, every hop is also authenticated directly from the local machine |

**Unknown extensions are always ignored**, with no error.

---

## 8 Banner (`SSH_MSG_USERAUTH_BANNER`, 53)

| # | Type | Field |
| :-: | --- | --- |
| 1 | `byte` | 53 |
| 2 | `string` | Text (UTF-8) |
| 3 | `string` | Language tag (ignored) |

- **May arrive at any time during authentication, and multiple times.**
- Passed to `SshConnectionOptions.BannerHandler`.
- 〔Decision〕Limits: each ≤ 64 KiB, cumulative ≤ 256 KiB, count ≤ 1024. Disconnect when exceeded.
- Same as §6.4 item 6: this is untrusted text, and the documentation must state so.

---

## 9 Edge cases and errors quick reference

| Situation | Failure reason | Notes |
| --- | --- | --- |
| `SERVICE_REQUEST` rejected | `ProtocolError` | Server does not provide `ssh-userauth`; extremely rare |
| All methods tried without success | `AuthenticationMethodExhausted` | **Carries the per-attempt record** (§3.4) |
| Server disconnects after hitting its own `MaxAuthTries` | `Disconnected` | §2.2 item 3. Public keys are exempt from the library's failure cap; this is the backstop for their total |
| Private key is legacy encrypted PEM (`Proc-Type: 4,ENCRYPTED`) | `Unsupported` | §4.6. `SshPrivateKeyException.NeedsPassphrase = false` — do not prompt for a passphrase again |
| Server offers only `keyboard-interactive` and we have no matching credential configured | `TwoFactorRequired` | 〔Decision〕A separate reason code — so the UI can say "this machine requires a one-time code" |
| `INFO_RESPONSE` count mismatch | `ProtocolError` | |
| Interaction rounds / prompt count / length exceeded | `ProtocolError` | §6.4 |
| Banner limits exceeded | `ProtocolError` | §8 |
| `EXT_INFO` in an illegal position | `ProtocolError` | §7.1 |
| Channel message (80–127) received during authentication | `ProtocolError` | The connection protocol has not started before authentication completes |
| Authentication timeout | `Timeout` | 〔Decision〕Independent of `ConnectTimeout`: `AuthenticationTimeout` defaults to 2 minutes — the user has to dig out their phone for the one-time code |
| `gssapi-with-mic`: the OID in `GSSAPI_RESPONSE` differs from the one we sent | `ProtocolError` | §10.5 rule 1 |
| `gssapi-with-mic`: token rounds / length / number of `GSSAPI_ERROR`s over the limit | `ProtocolError` | §10.8 |
| `gssapi-with-mic`: a number that must not appear during the exchange (63 / 64 / 66, or an unlisted 60–79) | `ProtocolError` | §10.5 rule 8 |

〔Decision〕**Authentication timeout is timed independently**, for the same reason as the host key verdict (§03 5.3):
no step that requires human involvement should be interrupted by a timeout designed for network round trips.

---

## 10 `gssapi-with-mic` (RFC 4462 §3) — Kerberos single sign-on

> Signs in with the Kerberos ticket the current OS user already holds (a Windows domain logon, or the ticket cache after `kinit` on Linux / macOS),
> with no password and no private key. A common requirement on corporate networks and in AD environments.

### 10.1 Scope

| In | Out |
| --- | --- |
| The `gssapi-with-mic` method (RFC 4462 §3) | `gssapi-keyex` and the `gssapi-*` key exchanges (RFC 4462 §2) — host identity is already covered by host keys / host certificates |
| A single mechanism, **Kerberos V5**, OID `1.2.840.113554.1.2.2` | The SPNEGO mechanism (`1.3.6.1.5.5.2`) and NTLM — servers (OpenSSH) accept only the bare Kerberos mechanism |
| Using an **existing** ticket (the OS credential cache) | Fetching tickets from the KDC ourselves (doing `kinit` for the user, which needs their password) — getting tickets is the OS's and the user's job |
| Optional credential delegation (handing a forwardable ticket to the server) | The early-draft `gssapi` method without a MIC — its result is not bound to the session |

〔Decision〕**GSS-API goes through the BCL's `NegotiateAuthentication`** (SSPI on Windows, the system GSSAPI library on Linux / macOS),
with the package `Kerberos`. No new dependency and no GSSAPI P/Invoke — the BCL absorbs the platform differences (dependency rules, 3.3).
The authenticator calls it through an internal "security context" interface; unit tests swap in a fake context and need no KDC.

### 10.2 Credential

`GssApiCredential` (the fourth kind of `SshCredential`; the 〔Decision〕 in §2.2 is updated accordingly):

| Property | Meaning | Default |
| --- | --- | --- |
| Target host name | The name used to build the service principal `host@<name>` | empty = the host name this hop was dialed with (§10.6) |
| Allow delegation (`AllowDelegation`) | Whether to hand a forwardable ticket to the server (so `ssh` / file shares onward from it need no password) | **off** |
| Can authenticate without interaction | Always yes — it only uses the cached ticket and never prompts | yes |

Method name `"gssapi-with-mic"`; the label in the attempt record (§3.4) is `Kerberos`.

〔Decision〕**Delegation is off by default.** Delegating hands the target host a ticket that can act as the user towards other services,
and root on the target host can use it to impersonate the user. Delegation is requested only when the caller explicitly turns it on.

### 10.3 Request

| # | Type | Field |
| :-: | --- | --- |
| 1–4 | | Common (§2.3), method name `"gssapi-with-mic"` |
| 5 | `uint32` | Number of mechanisms — 〔Decision〕always 1 |
| 6 | `string` | The **DER encoding** of the mechanism OID (including the tag `0x06` and the length byte). Kerberos V5 is 11 bytes: `06 09 2A 86 48 86 F7 12 01 02 02` |

〔Decision〕**Produce the first token locally before sending the request.** The first step of building the security context needs no input from the server;
if that step already fails (no ticket, KDC unreachable, no such service principal), the credential is recorded as `SkippedNoMaterial` (§3.4)
and **no request is sent** — the server's `MaxAuthTries` is not wasted, and the attempt record states the local reason.

### 10.4 Method-specific messages (range 60–79)

| No. | Name | Direction | Fields |
| :-: | --- | --- | --- |
| 60 | `SSH_MSG_USERAUTH_GSSAPI_RESPONSE` | server → client | `string` mechanism OID chosen by the server (DER) |
| 61 | `SSH_MSG_USERAUTH_GSSAPI_TOKEN` | both | `string` token |
| 63 | `SSH_MSG_USERAUTH_GSSAPI_EXCHANGE_COMPLETE` | client → server | (none) |
| 64 | `SSH_MSG_USERAUTH_GSSAPI_ERRTOK` | client → server | `string` error token |
| 65 | `SSH_MSG_USERAUTH_GSSAPI_ERROR` | server → client | `uint32` major status ‖ `uint32` minor status ‖ `string` message (UTF-8) ‖ `string` language tag |
| 66 | `SSH_MSG_USERAUTH_GSSAPI_MIC` | client → server | `string` MIC |

〔Caution〕60 and 61 share their numbers with `publickey`'s `PK_OK` (60) and `keyboard-interactive`'s `INFO_REQUEST` / `INFO_RESPONSE` (60 / 61).
The meaning of the method-specific range is **determined only by the method currently in progress**; it must never be decoded without that context.

### 10.5 Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Security context (SSPI / GSSAPI)
    participant S as Server

    C->>G: Initialize (target host@name, require mutual auth + integrity, optional delegation)
    G-->>C: First token (failure → SkippedNoMaterial, no request sent)
    C->>S: USERAUTH_REQUEST · gssapi-with-mic · 1 mechanism (Kerberos)
    alt Server does not accept the mechanism
        S->>C: USERAUTH_FAILURE
    else
        S->>C: GSSAPI_RESPONSE (chosen mechanism)
        C->>S: GSSAPI_TOKEN (first token)
        loop Until the local context is established
            S->>C: GSSAPI_TOKEN
            C->>G: Feed it in
            G-->>C: Next token (possibly none)
            opt There is a token
                C->>S: GSSAPI_TOKEN
            end
        end
        Note over S: GSSAPI_ERROR (65) may be interleaved at any time
        C->>G: Compute the integrity check value over the MIC input
        C->>S: GSSAPI_MIC
        S->>C: SUCCESS / FAILURE(partial_success?)
    end
```

**Rules, one by one**:

1. **The OID in `GSSAPI_RESPONSE` must be byte-for-byte identical to the one we sent**; otherwise it is a protocol error — we offered only one mechanism, so the server cannot pick another.
2. After `GSSAPI_RESPONSE`, send the first token **immediately** (it was produced before the request was sent, §10.3).
3. Feed each `GSSAPI_TOKEN` received afterwards into the security context: if it produces a token, reply with a `GSSAPI_TOKEN`; once the context reports "established", go to rule 5.
   A `GSSAPI_TOKEN` from the server after the context is already established → protocol error.
4. **`GSSAPI_ERROR` (65) may arrive at any point during the exchange, any number of times.** It is supplementary diagnostics only and does not change the flow:
   pass the message text through `PeerText.Sanitize`, record it in this attempt's `Detail`, then keep waiting for the next message.
5. **Once the context is established, two things must hold; otherwise abandon this attempt locally (record `Failure`)**:
   - mutual authentication has completed (the server has proved it is `host@name` as well) — without it, the server's Kerberos identity was never verified;
   - integrity protection is available — the MIC in the next step depends on it.
6. Send `GSSAPI_MIC` (66), with the MIC input from §10.7. Then read the result by the common rules: `SUCCESS`, `FAILURE` (including partial success, §3.3).
7. `USERAUTH_FAILURE` (51) during the exchange: this attempt failed; refresh the list of available methods and continue per §2.2.
8. A number from 60–79 not listed in this section, or one of 63 / 64 / 66 (which only the client may send), during the exchange → protocol error.

〔Decision〕**Never send `GSSAPI_EXCHANGE_COMPLETE` (63).** It is the closing step for "no integrity protection", on which the server concludes authentication succeeded,
but the result is **not bound to this session's `session_id`** — a man in the middle could splice a Kerberos exchange from elsewhere onto this connection.
The Kerberos mechanism always provides integrity protection; if it really cannot, abandon locally per rule 5.

〔Decision〕**Do not send `GSSAPI_ERRTOK` (64).** The BCL security context does not hand out an error token on failure. On a local failure, simply abandon the attempt:
the next credential's `USERAUTH_REQUEST` makes the server abandon the previous round per RFC 4252 §5 ("the client MAY at any time continue with a new request, in which case the server MUST abandon the previous attempt");
with no next credential, authentication ends with `AuthenticationMethodExhausted` and the connection closes.

〔Caution〕This is the **only mid-exchange abandonment** outside the §3.4 rule "`SkippedNoMaterial` records only the credential's own problems, and only while no request is in flight", so it is recorded as `Failure`, not as a skip.
It cannot misalign responses: a local failure only happens **after feeding in a server token, at a point where it is our turn to speak** — the server is waiting for our token or MIC and has no response pending;
the first result read after the next request is that request's own.

### 10.6 Service principal name

- The form is the host-based service name `host@<name>` (the GSS-API hostbased service name type); under SSPI the equivalent spelling is `host/<name>`.
- 〔Decision〕`<name>` is the target host name given in the credential; if none is given, **the host name this hop was dialed with, verbatim** (what the user entered in the connection),
  **with no reverse-DNS canonicalization**. A name obtained by reverse lookup depends on the DNS PTR record, so whoever controls DNS could make the client request a ticket for a different host;
  environments that need alias mapping set the target host name in the credential explicitly.
- An IP literal is used as is — there is usually no matching service principal, so the first token fails and is recorded as `SkippedNoMaterial` per §10.3, with the real reason.
- Behind jump hosts each hop uses its own host name ([09 §5](09-dialing.md): every hop authenticates directly from this machine).

### 10.7 MIC input — must be byte-exact

Compute the GSS-API integrity check value (`GSS_GetMIC`, default quality of protection) over these bytes:

| # | Type | Field |
| :-: | --- | --- |
| 1 | `string` | `session_id` (the exchange hash from 03, from the first KEX, unchanged after rekeying) |
| 2 | `byte` | `SSH_MSG_USERAUTH_REQUEST` = 50 |
| 3 | `string` | User name (byte-for-byte as in the request) |
| 4 | `string` | Service name `"ssh-connection"` |
| 5 | `string` | Method name `"gssapi-with-mic"` |

〔Caution〕Same approach as the `publickey` signature input (§4.3): the prefix is a **length-prefixed** `session_id`, not raw bytes.
This input is **never sent**; it is only used to compute the MIC.

### 10.8 Limits

| Item | 〔Decision〕Limit | When exceeded |
| --- | --- | --- |
| Token round trips (number of `GSSAPI_TOKEN`s from the server) | 16 | Protocol error |
| Length of a single token | 64 KiB | Protocol error |
| Number of `GSSAPI_ERROR`s | 16 | Protocol error |
| Message length of a `GSSAPI_ERROR` | 4 KiB (truncated before it goes into `Detail`) | Truncated, no error |

A normal Kerberos exchange is a single round trip (AP-REQ / AP-REP), so 16 rounds is generous; a server returning tokens forever is a denial of service paid in CPU.

### 10.9 Failure classification

Five new `SshAuthDetailKind` values (added to the §3.4 table); the UI builds its text from kind and parameters:

| Kind | Parameters | When |
| --- | --- | --- |
| `GssApiUnavailable` | `Error` (the reason given by the local security context) | The first token cannot be produced |
| `GssApiMechanismRefused` | — | The server answers the request with `FAILURE` straight away |
| `GssApiExchangeFailed` | `Error` | The local security context fails mid-exchange |
| `GssApiServerError` | `ServerText` (the `GSSAPI_ERROR` message text, truncated to 4 KiB) | One entry per `GSSAPI_ERROR` received |
| `GssApiProtectionUnavailable` | — | The context was established, but mutual authentication did not complete or there is no integrity protection |

| Situation | Attempt record | Notes |
| --- | --- | --- |
| Producing the first token locally fails (no ticket, KDC unreachable, no such service principal, no GSSAPI library on the platform) | `SkippedNoMaterial` | No request sent (§10.3); `Detail` states the local reason |
| The server does not offer `gssapi-with-mic` | `SkippedNotOffered` | Common rule (§2.2) |
| The server answers the request with `FAILURE` straight away | `Failure` | It does not accept the Kerberos mechanism, or this user may not use it |
| The local security context fails mid-exchange | `Failure` | `Detail` gives the reason, plus any `GSSAPI_ERROR` text the server sent |
| Mutual authentication incomplete / no integrity protection | `Failure` | §10.5 rule 5 |
| `FAILURE` after sending the MIC | `Failure` (or `PartialSuccess`) | The MIC was rejected, or the server's account mapping (`.k5login`) does not allow this principal |
| OID mismatch, limits exceeded, a message number that must not appear | Connection-level `ProtocolError` | §10.5 rules 1, 3 and 8, §10.8 |
