# 09 · Dialing: Proxies, Jump Hosts and Proxy Commands

> Normative basis: RFC 1928 (SOCKS Protocol Version 5); RFC 1929 (Username/Password Authentication for SOCKS V5);
> RFC 9110 §9.3.6 (the `CONNECT` method), §11.7 (`Proxy-Authenticate` / `Proxy-Authorization`),
> §15.5.8 (407); RFC 7617 (the Basic authentication scheme); RFC 4254 §7.2 (`direct-tcpip`);
> RFC 8305 (Happy Eyeballs Version 2);
> OpenSSH `ssh_config(5)`'s `ProxyJump`, `ProxyCommand`, `Include`, `Match` and others (**behavior descriptions only**).
>
> Implementation: `Transport/` (L1). Architectural position: see `design/architecture.md` §5.1.
>
> 中文：[`../../../zh/ssh/spec/09-dialing.md`](../../../zh/ssh/spec/09-dialing.md)

---

## 1. Why this layer gets its own chapter

The dialing layer answers one question: **give me a readable and writable byte stream whose other end is the target SSH service.**
How it gets there — direct, via SOCKS5, via an HTTP proxy, via another SSH host, via an external program —
is the dialer's business; the version exchange and key exchange above it **cannot tell the difference**.

〔Decision〕All ways of getting there are implementations of the same interface, **and they can be nested within each other**:
"reach C via jump host B, where jump host B can only be reached through a SOCKS5 proxy" is a composition of three dialers,
not one dialer with three boolean switches. Nesting works uniformly as follows:

> Every proxy-type dialer has an inner dialer for "**how to reach the proxy itself**", which defaults to direct TCP.

---

## 2. General conventions

### 2.1 Host names are not resolved locally

〔Decision〕Except for the one dialer responsible for establishing the TCP connection, **no dialer may resolve the target host name locally**.
The host name is passed as-is to the proxy / jump host, which resolves it:

- Internal domain names simply cannot be resolved locally;
- Local resolution leaks "which host was accessed" to the local DNS, defeating the purpose of using a proxy.

If the target is an IP literal, send it as an IP; otherwise send it as a domain name.

### 2.2 Failures must say which hop

〔Decision〕A dialing failure throws `SshConnectException`, and `Hops` gives the result of **every hop** on the path
(`spec/08-failures.md` §5.2):

| Field | Meaning |
| --- | --- |
| `Kind` | `Tcp` / `Socks5` / `HttpConnect` / `SshJump` / `ProxyCommand` / `InMemory`; a dialer the caller implemented is always `Custom` |
| `Target` | The endpoint this hop is trying to reach (`host:port`) |
| `Succeeded` | Whether this hop succeeded |
| `Elapsed` | Time spent on this hop |
| `Detail` | Additional explanation on failure (the proxy's own words, error codes) |

The order is **nearest to farthest**: item 0 is the hop closest to the local machine.
When an inner dialer fails, the outer dialer **preserves** the hop information given by the inner one **as-is**, and only appends its own after it (if it got as far as itself).
〔Decision〕When `DialHops` rewraps an exception only to add hop information, the original `FailureKind` and parameters (`Via` / `Target` / `ProxyReplyCode` / `ProxyReply`) are carried over unchanged;
the kind is a required parameter of `ProxyDialing.Refused` / `Misconfigured`, so a forgotten classification is caught at compile time.

〔Decision〕**`ISshTransportDialer` does not ask implementers to declare "what kind am I".** It used to have a public `Kind` member: an implementation that picks its route on every dial
(direct this time, through a proxy next time — the host's proxy dialer works that way) cannot give a true value and could only record "the last one"; and the member was only read when the dialer served as a proxy's inner dialer (`via`).
Now only the library's own dialers report a kind, and a dialer the caller implemented is always recorded as `Custom` in the hop information — the only answer that cannot be wrong.
For the same reason, the host key decision material (`SshHostKeyContext`) dropped `HopKind`, which was never assigned and was always `Tcp`: trust is about the logical host, not how it was reached.

Reason code conventions:

| Situation | `Reason` | Kind (`FailureKind`, `08-failures.md` §5.2) |
| --- | --- | --- |
| The proxy itself cannot be reached (when dialing the proxy directly: cannot resolve, refused, timed out, unreachable) | `ProxyUnreachable` (retryable); which of them is in `InnerException` (the original `DnsFailure` / `TcpRefused` / `TcpTimeout` / `TcpUnreachable`) and in `Hops`. When the proxy is reached through another proxy or a jump host (nesting), the reason that hop reported is kept. 〔History〕This used to be the same as a direct connection, so callers could not tell whether the target or the proxy was down, and the host had to rewrite every proxy failure into `ProxyRefused` | `ProxyConnectFailed` (`Via` is the proxy, `Target` the destination; when nested, that hop's own kind is kept) |
| The proxy refuses to forward to the target | `ProxyRefused` | SOCKS5 `Socks5ConnectRefused` (§3.4), HTTP `HttpConnectRefused` (§4.2), jump host `JumpForwardRefused` (§5) |
| The proxy requires authentication and we have no credentials | `ProxyAuthRequired` | — (the reason code already says it) |
| The proxy rejects the credentials we configured | `ProxyAuthFailed` | — |
| The request cannot even be sent locally: the host name does not fit the proxy protocol, the credentials are too long, the `ProxyCommand` shell cannot start | `InvalidConfiguration` | A host name that does not fit the request `ProxyTargetNameInvalid` (`Target` is that name), SOCKS5 credentials too long `Socks5CredentialsTooLong` |
| What the proxy says does not conform to the protocol | `ProxyRefused`, with `Detail` stating what was received | SOCKS5 `Socks5VersionMismatch` / `Socks5UnexpectedMethod` / `Socks5InvalidAddressType` (§3), HTTP `HttpProxyNotHttp` / `HttpProxyResponseTooLarge` (§4.2) |
| The proxy accepts the connection but never answers the handshake, and the connect timer fires | `Timeout` (`Phase` is `Dialing`), with `Hops` recording "reached the proxy + this hop failed" — the same approach as for jump hosts (§2.4), not reported as "TCP connect timed out" | `ProxyHandshakeTimeout` |
| The proxy accepts the connection and drops it halfway through the handshake | The original reason code is kept | `ProxyClosedDuringHandshake` |

### 2.3 No over-reading when reading handshake replies

〔Decision〕Immediately after the proxy handshake, the stream carries the SSH server's identification string —
the server speaks first as soon as it is connected, and **its first byte may arrive in the same TCP segment as the proxy's reply**.
Therefore:

- Replies of determinate length (SOCKS5) are read by that exact length, not one byte more;
- Replies of indeterminate length (HTTP response headers) may over-read in one go, but the over-read bytes **must** be handed back to the upper layer as-is
  (the returned stream first yields these bytes, then continues reading from the underlying stream).

### 2.4 Timeouts and cancellation

- The connect timeout (`SshConnectionOptions.ConnectTimeout`, 30 seconds by default) is **one** timer covering dialing (the whole path:
  direct TCP, proxy handshakes, every jump host), the version exchange and the key exchange; authentication has its own (`AuthenticationTimeout`, 2 minutes by default).
  Every hop is also bound by the caller's cancellation token.
- Dialers set no limit of their own by default: `TcpTransportDialer.ConnectTimeout` defaults to infinite, and the TCP step is governed by the connect timeout;
  if one is set explicitly, whichever fires first wins. 〔Decision〕The TCP step used to be fixed at 30 seconds — users who set a longer connect timeout
  (satellite links, transoceanic jump hosts) still had TCP cut off at 30 seconds, and that 30 seconds appeared in no configuration anywhere.
- During the host key decision, the connect timer is **paused** (`03-key-exchange.md` §5.3);
  a decision inside a jump hop likewise pauses the **outer** timer — the entire connection setup of that inner hop happens within the outer dialing phase.
  Pausing the outer timer (for the decision here and for the authentication in the next item) settles its account by the time actually used as well: if the outer budget is already used up by then,
  the outer timeout is declared on the spot, the inner hop is cancelled with it, and no person is asked.
- 〔Decision〕**Authentication on a jump host pauses the outer timer too.** Jump host authentication is often waiting for a person (typing a password, reading a one-time code off a phone);
  it runs under the jump host's own authentication timer. Counted against the outer connect timeout, a user spending twenty seconds on a one-time code for the jump host
  would long since have run out a fifteen-second outer connect timeout. The outer connect timeout is designed for network round trips; time spent waiting for a person does not belong in it.
- 〔Decision〕**Pausing still holds when the jump connection is built by the caller's callback.** Callers that prepare credentials per hop (connecting to ssh-agent first, say) use
  `DialerChain.Jump(endPoint, (context, ct) => …)`: once the callback has the hop's `SshConnectionOptions` ready,
  it connects with `context.ConnectAsync(options, ct)` rather than calling `SshConnection.ConnectAsync` directly — the context carries the outer timer in.
  The callback used to receive only a cancellation token, so the outer timer could not be passed in: the host takes this path for every hop, and typing a one-time code on a jump host for longer than the outer connect timeout got cut off.
- When the outer timer expires inside a jump hop, the failure is `Timeout` (`Phase` `Dialing`), the message says it timed out while connecting via which jump host,
  or while the jump host was forwarding to the target, and `Hops` marks that hop. 〔Decision〕It is not reported as "TCP connect timed out": the outer connection is indeed still "dialing",
  but what is stuck is the jump host's handshake or forwarding, not the local TCP. If the caller cancelled, that propagates as cancellation, not as a timeout —
  the inner hop sees the same cancelled token, so only the timer itself remembering "did I expire" can tell the two apart.
- 〔Decision〕After connecting, the time spent in each phase is exposed (`SshConnection.ConnectTimings`: dialing, version exchange, first key exchange, authentication). Key exchange and authentication **include the time spent waiting for a person**
  (the host key decision, typing a password or one-time code) — the timer pauses during that time, but the elapsed time is recorded as it is: troubleshooting asks "how long did this step actually take".

### 2.5 Direct TCP: staggered concurrent attempts for multiple addresses (RFC 8305)

`TcpTransportDialer` is the only dialer that resolves host names locally (§2.1). If the target is an IP literal it connects directly;
otherwise it first resolves the name and gets **all** addresses (it does not do the RFC 8305 §3 "use whichever of A and AAAA answers first"), then connects by these rules:

1. **Interleave by address family**: start with the family of the first address in the resolver's result (the system resolver has already sorted by the address selection rules — usually IPv6),
   then alternate one of this family, one of the other (RFC 8305 §4).
2. **Staggered starts**: connect to the first; whenever `AttemptDelay` (250 ms, the value recommended by RFC 8305 §5) passes without a result, start the next;
   if an attempt in progress **fails, start the next immediately** without waiting out the delay.
3. **The first to connect wins**: all other attempts still in progress are cancelled; any that happened to connect just before being cancelled are closed right away — an unwanted connection must not linger.
4. If all fail, the **last** failure is reported, classified as `DnsFailure` / `TcpRefused` / `TcpTimeout` / `TcpUnreachable` (`08-failures.md` §3),
   with a single `Tcp` entry in `Hops`. 〔Decision〕The classification follows the socket error faithfully: not found, a temporary DNS failure (`EAI_AGAIN`, the most common one when the network is down)
   and an unrecoverable DNS error → `DnsFailure`; refused → `TcpRefused`; timed out → `TcpTimeout`; network or host unreachable, local network down,
   host not responding → `TcpUnreachable`; anything else (a local firewall blocking outbound traffic, a local address not available, …) → `Unknown`, with kind `TcpConnectFailed` and `Target`;
   the error code is in the inner `SocketException` — a caller can say "connecting to X failed" plus the system's own words without parsing a sentence.
   Anything unrecognized used to be reported as `TcpRefused`: with the network down, the user saw "connection refused" and went checking the server.

```mermaid
sequenceDiagram
    participant C as Us
    participant A as Address 1 (IPv6)
    participant B as Address 2 (IPv4)

    C->>A: SYN
    Note over C: No result within 250 ms
    C->>B: SYN
    B->>C: SYN-ACK
    Note over C: Address 2 wins
    C--xA: Cancel (a late connection is closed right away)
```

〔Decision〕**Addresses are not tried one by one.** On networks that "advertise IPv6 but IPv6 doesn't work" (not rare), trying sequentially means the first IPv6 address
has to wait out the system's SYN timeout (about 21 seconds on Windows) before IPv4 gets a turn, by which time most of the connect timeout is gone.
Staggering attempts 250 ms apart costs only the occasional extra SYN.

Every connection disables Nagle (on an interactive shell that is about 40 ms of delay per keystroke) and enables TCP keep-alive when requested.

---

## 3. SOCKS5 (RFC 1928 / RFC 1929)

```mermaid
sequenceDiagram
    participant C as Us
    participant P as SOCKS5 proxy
    participant T as Target SSH service

    C->>P: Greeting: version 5, supported auth methods
    P->>C: Selected method
    opt "Username/password" selected
        C->>P: Sub-negotiation: version 1, username, password
        P->>C: Sub-negotiation result (0 = success)
    end
    C->>P: Request: CONNECT, target address, target port
    P->>T: Establish connection
    P->>C: Reply: result code, bound address, bound port
    Note over C,T: From here on it is a transparent byte stream — the SSH identification string starts here
```

### 3.1 Greeting

| Field | Length | Value |
| --- | :-: | --- |
| Version | 1 | `5` |
| Number of methods | 1 | 1 or 2 |
| Method list | N | Always includes `0` (no authentication); adds `2` (username/password) when credentials are configured |

The reply is two bytes: version (must be `5`) and the selected method.
Selecting `0xFF` means "no acceptable methods": judged `ProxyAuthRequired` if we have no credentials configured, `ProxyRefused` if we do (kind `Socks5NoAcceptableMethod`).
Selecting a method we did not offer is a protocol error (`ProxyRefused`, kind `Socks5UnexpectedMethod`, `ProxyReplyCode` is that method byte); a version byte other than `5` is `Socks5VersionMismatch`.

### 3.2 Username/password sub-negotiation (RFC 1929)

| Field | Length | Value |
| --- | :-: | --- |
| Sub-negotiation version | 1 | `1` |
| Username length | 1 | 1–255 |
| Username | N | UTF-8 |
| Password length | 1 | 1–255 |
| Password | N | UTF-8 |

〔Decision〕When the encoded username or password exceeds 255 bytes, **reject locally** (`InvalidConfiguration`, kind `Socks5CredentialsTooLong`); do not truncate.
The reply is two bytes: sub-negotiation version and status; a non-zero status is judged `ProxyAuthFailed` (credentials rejected).

### 3.3 Connect request

| Field | Length | Value |
| --- | :-: | --- |
| Version | 1 | `5` |
| Command | 1 | `1` (CONNECT) |
| Reserved | 1 | `0` |
| Address type | 1 | `1` IPv4 / `3` domain name / `4` IPv6 |
| Target address | 4 / 1+N / 16 | The domain-name form is a one-byte length followed by the name (max 255; non-ASCII names are converted to Punycode first, and a name that cannot be converted or is too long is judged `InvalidConfiguration`) |
| Target port | 2 | Big-endian |

### 3.4 Reply

Version, result code, reserved, address type, bound address, bound port — same layout as the request.
The length of the bound address is determined by the address type (the domain-name form reads a one-byte length first). **The whole reply must be read**,
otherwise the remaining bytes would be taken as the SSH identification string.

| Result code | Meaning (written to `Detail`) |
| :-: | --- |
| 0 | Succeeded |
| 1 | General proxy server failure |
| 2 | Not allowed by ruleset |
| 3 | Network unreachable |
| 4 | Host unreachable |
| 5 | Connection refused by target |
| 6 | TTL expired |
| 7 | Command not supported |
| 8 | Address type not supported |

Any non-zero code is judged `ProxyRefused`, kind `Socks5ConnectRefused`, with the result code in `ProxyReplyCode` — a UI words "not allowed by ruleset", "connection refused by the target"… from it instead of parsing a sentence.
An address type other than 1 / 3 / 4 in the reply is judged `ProxyRefused`, kind `Socks5InvalidAddressType` (`ProxyReplyCode` is that byte).

---

## 4. HTTP CONNECT (RFC 9110 §9.3.6)

```mermaid
sequenceDiagram
    participant C as Us
    participant P as HTTP proxy
    participant T as Target SSH service

    C->>P: CONNECT host:port HTTP/1.1<br/>Host: host:port<br/>[Proxy-Authorization: Basic …]
    P->>T: Establish connection
    P->>C: HTTP/1.1 200 … (response headers, ended by an empty line)
    Note over C,T: After the empty line it is a transparent byte stream
```

### 4.1 Request

- Request line: `CONNECT` space target space `HTTP/1.1`, where the target is `host:port` (IPv6 literals in square brackets).
- A `Host` header is mandatory, with the same value as the request target.
- When credentials are configured, send `Proxy-Authorization: Basic <base64(username:password)>` (RFC 7617, UTF-8).
  〔Decision〕**Send it on the first request**, rather than waiting for a 407 and retrying — a retry means the proxy may close this connection,
  and an extra round trip on the connection setup path is pure latency.
- All line endings are `CRLF`; the request ends with an empty line.

〔Decision〕**The host name is validated before it goes into the request, and if it fails the proxy is not contacted at all.** Non-ASCII names are converted to Punycode
per IDNA (as for SOCKS5 — the request is encoded as ASCII, and encoding them directly would turn them into `?`); after conversion only letters, digits and `.` `-` `_` are allowed;
a name containing a colon must parse as an IPv6 address and is re-formatted from the parsed address. Otherwise `SshConnectException` is thrown (`InvalidConfiguration`, not retryable).
Rationale: with the host name pasted verbatim into the request line and the `Host` header, a `\r\n` in it could inject headers into the request sent to the proxy;
and host names often do not come from whoever wrote the configuration (`ssh://` links, imported sessions, the quick-connect box).

### 4.2 Response

- Read up to the first empty line (`CRLF CRLF`); response headers are capped at 16 KiB, and exceeding that is judged `ProxyRefused` (kind `HttpProxyResponseTooLarge`); a reply that is not HTTP at all is `HttpProxyNotHttp`.
- A 2xx status code is success; over-read bytes are handed back to the upper layer (§2.3).
- 〔Decision〕A 1xx (except 101) is an interim response: skip it and read on to the final response (RFC 9110 §15.2); several interim responses together are still bound by the response header size limit.
  〔History〕Early versions treated it as a refusal.
- 407: judged `ProxyAuthRequired` if no credentials are configured; if they are configured (meaning they were rejected) it is judged `ProxyAuthFailed`,
  with `Detail` carrying the value of the `Proxy-Authenticate` header. 〔Decision〕The two are separate: one means "configure them", the other "correct them"; they used to share `ProxyAuthRequired`,
  so the host had to tell them apart by whether credentials were configured.
- Other status codes are judged `ProxyRefused`, with `Detail` carrying the status line; kind `HttpConnectRefused`, `ProxyReplyCode` is the status code and `ProxyReply` the status line as received (from the proxy, unsanitized).
- 〔Decision〕When the target port is 22 and the proxy replies 403 / 405 / 501, **give a suggestion directly** in the message:
  "this proxy may only allow 80/443 — please use SOCKS5 instead, or have the server listen on 443".
  This is a frequent failure that users have no way of guessing (`08-failures.md` §5.2).

### 4.3 What we do not do

- No NTLM / Negotiate / Digest. They all require multiple round trips and are rare in SSH dialing scenarios;
  users who need them implement their own dialer.
- Redirects are not followed.

### 4.4 TLS (`DialerChain.Tls`, RFC 8446)

`DialerChain.Tls(options, via)` wraps a TLS layer around **the endpoint** that `via` connects to — it is not a separate hop, and the hop information records the kind of `via`.
The handshake is done by the BCL's `SslStream`, with the protocol version chosen by the operating system. Two uses:

- **HTTPS proxy**: as the inner dialer of an HTTP proxy, `HttpConnect("proxy", 443, via: DialerChain.Tls())` — the leg to the proxy runs over TLS, so Basic credentials no longer cross the network in clear text.
- **SSH wrapped in TLS on port 443** (networks that only allow HTTPS, with deep packet inspection): used directly as the connection's dialer, with sslh / stunnel on the server stripping the TLS before handing over to sshd.

〔Decision〕**Certificate validation is strict by default**: by the system's rules (trusted chain, matching name, within validity). When a self-hosted stunnel uses a self-signed certificate,
pin that certificate's fingerprint with `SshTlsOptions.RemoteCertificateValidation` rather than accepting everything — TLS that accepts everything does not stop a man in the middle
(SSH's own host key check still applies, but proxy credentials carried inside the TLS are exposed). `SshTlsOptions.ServerName` overrides the SNI and the name checked (for connecting by IP to a certificate issued for a domain).

〔Decision〕**A failed handshake is reported as `TlsFailed`** (dialing phase, with hop information): an untrusted certificate, a mismatched name, or a peer that does not speak TLS.
When `via` cannot reach the endpoint, `via`'s failure is reported as is (not as a TLS problem); when the connection's timer expires, it is `Timeout`.

〔Note〕On a failed handshake `SslStream` sends its alert with a **synchronous** `Write`, while in-memory streams and jump-host channel streams only support asynchronous writes —
the resulting `NotSupportedException` would hide the real handshake failure. During the handshake the carrier stream swallows that one kind of failure of a synchronous write (the alert is a courtesy; the connection is torn down right after), and behaves normally after the handshake.

---

## 5. Jump hosts (`ProxyJump`, RFC 4254 §7.2)

```mermaid
sequenceDiagram
    participant C as Us
    participant J as Jump SSH service
    participant T as Target SSH service

    C->>J: Full connection setup (version exchange, key exchange, authentication)
    C->>J: CHANNEL_OPEN "direct-tcpip"<br/>host=target port=port
    J->>T: connect
    J->>C: CHANNEL_OPEN_CONFIRMATION
    Note over C,T: This channel is the byte stream to the target — run another full SSH on top of it
```

- The jump host is itself a full SSH connection, with its own credentials, host key policy and its own dialer
  (so a jump host can in turn be reached via a proxy or another jump host — nesting).
- The target address is resolved **from the jump host's point of view** (§2.1).
- The originator address of `direct-tcpip` is filled with `127.0.0.1`, port `0`: we have no real originating socket,
  and fabricating a realistic-looking address would only mislead the server's logs.
- A rejected channel is judged `ProxyRefused` (kind `JumpForwardRefused`; the inner exception is the channel exception with its own kind), with `Detail` carrying the reason code and description from `CHANNEL_OPEN_FAILURE`;
  a failure to connect to the jump host is thrown as-is, but `Hops` marks the failure as being at the jump hop. 〔Decision〕**When the jump host's own authentication fails, an `SshAuthenticationException` is still thrown**: the per-attempt records and the methods the server offered stay at the top level, and the message names the hop (one already reported this way from a deeper hop passes through unchanged rather than being wrapped again). 〔History〕It used to be rewritten to `SshConnectException`, leaving that structured information only in `InnerException`, so the host treated it as "cannot connect" rather than "authentication failed".
  〔Decision〕**Only `CHANNEL_OPEN_FAILURE` means "refused to forward".** If the jump host itself drops or violates the protocol while the tunnel is being opened, report its own reason code
  (`ClosedByPeer` is retryable, `ProtocolError` is not), with `Hops` still marking the forwarding hop. This used to be rewritten to `ProxyRefused` every time, so a dropped connection was described as "the jump host refused".
- 〔Decision〕The returned stream **owns** the jump connection: when the stream is disposed, first close the channel, then dispose the jump connection.
  The jump connection is not shared with other dials — sharing would make one connection's lifetime depend on another's.
- When the jump connection drops mid-way, reads on the stream throw the jump connection's failure (**not** end-of-stream, `05-connection.md` §4.4) and writes fail —
  the target connection drops with it, which is expected. Reads end only when the channel is closed normally (the jump host side sent EOF / CLOSE).
- Host key decisions and authentication on the jump host both pause the outer connect timer; when the outer timer expires in this hop, the failure says which hop timed out (§2.4).
- Kinds (`SshConnectException.FailureKind`, `Via` is the jump host, `Target` the destination): the jump host cannot be reached `JumpConnectFailed` (the reason code is that hop's, with its exception inside),
  connecting via the jump host timed out `JumpConnectTimeout`, refused to forward `JumpForwardRefused`, failed while forwarding (the jump host dropped or violated the protocol) `JumpForwardFailed`, forwarding timed out `JumpForwardTimeout`.

### 5.1 A channel as a byte stream

When treating an SSH channel as a bidirectional byte stream:

- Read: the channel's stdout; reaching the end means the peer sent EOF or closed the channel. If the connection carrying the channel dies mid-way, the read throws that connection's failure;
  if that connection was disposed locally, the read throws `ObjectDisposedException` (`05-connection.md` §4.4).
- Write: writes go to the channel's stdin; subject to the peer's window (writes wait for window, no data is dropped).
- Flush: returns only once every byte written has been **handed to the session for sending** (has left the local stdin pipe);
  if the channel closes first with bytes still unsent, it throws `IOException` rather than pretending to succeed. Synchronous `Flush` does not wait; it is a no-op.
- Dispose: first flush stdin and send EOF (with a deadline), then close the channel. Closing directly would drop the part still waiting for window —
  and "write, then close" is the most common usage on jump hosts and tunnels.
- Seeking and length are not supported.

---

## 6. Proxy commands (`ProxyCommand`)

- Start an external program; **its standard input and output are the byte stream to the target**; standard error is collected
  and written into the exception message on failure (many proxy programs explain the reason only on stderr).
- Substitutions in the command line (`ssh_config(5)`): `%h` target host, `%p` port, `%r` username, `%n` original host name, `%%` a percent sign.
- The command is interpreted by the system shell: `/bin/sh -c` on Unix-like systems, `cmd.exe /c` on Windows.
- 〔Decision〕**Check the values before substituting `%h` / `%n` / `%r`**: host names may only contain letters, digits and `.` `-` `_` `:` (IPv6),
  user names only letters, digits and `.` `-` `_` `@`; if anything else is present (shell metacharacters, `%`, whitespace, control characters), nothing is substituted and dialing fails with
  `InvalidConfiguration` (not retryable — retrying changes nothing; the input has to change).
  Host and user names often don't come from whoever wrote the config (an `ssh://` link, an imported session, a quick-connect box); substituted verbatim into a shell command line,
  `x;touch /tmp/pwn`, `x&calc` or `%VAR%` becomes a command that gets executed (the CVE-2023-51385 class).
  Values are rejected rather than escaped: the two shells have different quoting rules, and `cmd`'s are especially hard to get right; legitimate names only need these characters anyway.
- 〔Decision〕**Values starting with `-` are not substituted either** (same failure). Every character may be legal and the value can still turn into something else: `nc` / `ncat` / `socat` / `ssh`
  in the template parse values such as `-e` or `-oProxyUseFdpass` as **options** — argument injection (the same class as Git's CVE-2017-1000117).
  Legitimate host and user names do not start with `-`.
- The program exits before connecting (before it has written anything to stdout): judged `ProxyRefused` (`Phase` is `Dialing`, kind `ProxyCommandExited`: `Via` is the command line, `ProxyReplyCode` the exit code, `ProxyReply` the end of stderr), with the message carrying the exit code and the tail of stderr (not truncated, at most 4096 characters),
  and `Hops` carrying the `ProxyCommand` hop. 〔Decision〕It used to throw an `IOException`, which connection setup classified as "the peer closed the connection", with the message cut to 256 characters —
  proxy programs often explain the failure only on the last line of stderr, which is exactly the part that was cut. A program that exits with a non-zero code after it has written data means the connection dropped (`ClosedByPeer`); the message carries stderr as well.
- The local shell cannot start (the program `ComSpec` points to is missing or not executable): judged `InvalidConfiguration` — retrying will not help.
- When the stream is disposed, close the program's standard input to give it a chance to exit gracefully; if it still has not exited after a short wait, terminate the whole process tree.
- 〔Decision〕**The program ends when this process exits (including a crash or being killed)**, so no orphan keeps holding the connection to the target: on Windows it is placed in a job object that closes with this process (`cmd.exe` and the whole tree it started end together); on Linux it gets a parent-death signal (only the direct child; `/bin/sh -c` running a single command usually replaces itself with that program). macOS has no equivalent and is unchanged (since 2026-12-07).
- 〔Limitation, stated honestly〕On Windows, a child process's standard input and output are anonymous pipes, and anonymous pipes do not support overlapped IO:
  asynchronous reads and writes on them are completed by the runtime in a blocking manner on thread-pool threads. This is a platform limitation, not a choice of this library;
  Unix-like systems do not have this problem. For scenarios that need pure async, use the SOCKS5 / HTTP / jump-host dialers.

---

## 7. From `ssh_config` to connection parameters

The result of parsing `ssh_config` must be able to **turn directly into** connection parameters; otherwise parsing is just decoration. The "values" in the table below are after tokenizing per §7.4, with quotes and escapes removed; mapping rules:

| `ssh_config` item | Connection parameter |
| --- | --- |
| `HostName` / `Port` / `User` | Target endpoint and username (when `User` is absent, use the default username given by the caller). In `HostName`, `%h` becomes the name the user typed and `%%` becomes `%` (`Host *.prod` with `HostName %h.example.com`); 〔History〕it used to be expanded only for `Match host` comparisons, and connecting used the literal `%h.example.com`. A `Port` (or the port in `ProxyJump host:port`) that is not an integer in 1–65535 is reported as `InvalidConfiguration`, naming the host and the value (`SshHostConfig.Port` itself yields 22); 〔History〕it used to be passed to the connection options as is, throwing a BCL argument exception |
| `IdentityFile` | Read the private keys one by one (`~` and tokens expanded, see below the table — the expanded paths are public via `SshHostConfig.ExpandIdentityFiles`, with `none` left out; silently skipped if the file does not exist); for encrypted private keys, ask the caller for the passphrase (`PassphraseProvider`), and skip if none is obtained. **A key that cannot be read skips only itself** (unrecognized format, wrong passphrase, no permission to read), and the caller is told the path and the reason via `SshConfigConnectOptions.IdentityFileSkipped`. Within one resolution each file (by full path) is read once, and jump hosts and the target share the same decrypted signer — one KDF run, one passphrase prompt; nothing is cached across calls |
| `IdentitiesOnly` | No extra action needed: this library never pulls keys from the agent automatically; which keys are used is determined entirely by the credential list. Keys from the configuration are placed **before** the caller's template credentials (consistent with `ssh` trying `IdentityFile` first) |
| `Compression yes` | Leaves the terminal profile at its default `Off`. Only an explicit terminal profile selection enables compression on the end target. Intermediate jump hosts and independent SFTP profiles use `none` in both directions. |
| `ServerAliveInterval` / `ServerAliveCountMax` | Keep-alive policy |
| `ConnectTimeout` | Connect timeout (`SshConnectionOptions.ConnectTimeout`, §2.4); each jump host uses its own host's configuration |
| `UserKnownHostsFile` | The host key policy uses that file instead (only the first path if several are given; `~` and `%d` `%u` `%h` `%r` `%%` are expanded for this host and user — 〔History〕`%h` / `%r` used to become empty strings, putting every host into one file); `none` / `/dev/null` → **no** `known_hosts` is read or written (`KnownHostsPolicy.WithoutFile`: every host counts as unseen, and accepting it records nothing). When `StrictHostKeyChecking` is `ask` / absent and the caller supplied a policy, this item has no effect (see the next row) |
| `StrictHostKeyChecking` | `yes` → reject unseen hosts; `accept-new` / `no` / `off` → accept and record (a **changed** key is still rejected); `ask` / absent → if the caller supplied `SshConfigConnectOptions.HostKeyPolicy`, use the caller's, even if the configuration sets `UserKnownHostsFile`; otherwise, with `UserKnownHostsFile` set, use that file and ask `AskUnknownHost` about unseen hosts (reject if no ask callback is given), and with neither set, use the default `known_hosts` and reject unseen hosts. `AskUnknownHost` is handed to the policy only when it asks: under `yes` / `accept-new` it is not called (`spec/03` §5) |
| `ProxyJump` | Comma-separated jump chain; each jump host is **resolved against the same configuration** (with its own `User`, `Port`, `IdentityFile`); `none` means not used. The first hop is reached through its own `ProxyJump` / `ProxyCommand`; **every later hop is reached through the previous one, and its own `ProxyJump` / `ProxyCommand` is not resolved** (〔History〕it used to be resolved and then discarded: a `ProxyCommand` was approved for nothing, and a cycle in a chain that was never used was still reported); 〔Decision〕a `ProxyJump` consisting only of the host itself (inherited from `Host *.corp` when the bastion forgot `ProxyJump none`) is treated as a direct connection rather than reported as a cycle. Which of the caller's credentials a jump host gets: see below |
| `ProxyCommand` | Proxy command dialer, **executed only with the caller's approval** (see below); `none` means not used. The value is the raw rest of the line, not tokenized (§7.4) |
| `CertificateFile` | Certificates, paired with the loaded private keys by the public key inside the certificate; the `key-cert.pub` next to each key is paired automatically too (ssh's default behavior). **The certificate goes before its key**: the certificate is presented first, falling back to the bare key when the server does not trust the CA. A certificate whose key is not among the loaded `IdentityFile`s, or that cannot be read, goes to `IdentityFileSkipped` |
| `ConnectionAttempts` | How many times to try dialing on failure (one second apart, at most 100): the dialer is wrapped, retrying only the dial itself (TCP, DNS, proxy, jump-host layer), with the jump chain and proxy command redone together; failures after the connection is established are not retried |
| `SetEnv` / `SendEnv` / `RemoteCommand` | Session parameters (`SshHostConfig.ApplyToShell`): `SetEnv name=value` (several per line and across lines, first one wins) plus the local environment variables selected by `SendEnv` wildcards (`-pattern` is not handled); `RemoteCommand` becomes the command run in the pseudo-terminal (`none` does not count). Values set explicitly in the template are left alone |
| `ForwardAgent` / `ForwardX11` / `ForwardX11Trusted` | Session parameters (agent and X11 forwarding for shell / exec), not connection parameters. Forwarding turned on by them is requested with `Continue` (`07-forwarding.md` §7.5.8): when there is no local agent / display, or the server refuses, the shell starts normally |
| Values of `ForwardAgent` | Four forms (`ssh_config(5)`): `yes` → forward the default agent; `no` (default) → do not forward; an agent socket path (with `~` and `%d` `%u` `%h` `%r` expanded) → forward that one; `$ENV_VAR_NAME` → forward the one the variable's value points to, and do not forward when the variable is unset or empty. `yes` / `no` are case-insensitive. 〔History〕It used to accept only `yes`: a configuration that gave a path was treated as `no`, and forwarding silently stayed off |
| `ForwardX11Timeout` | Validity period of the X11 forwarding turned on by `ForwardX11` (`07-forwarding.md` §7.5.7). `ssh_config` time format: a number followed by `s` / `m` / `h` / `d` / `w`, no unit means seconds, several parts add up (`1h30m`); `0` means no expiry. An invalid value is ignored and the default of 20 minutes applies |
| `KexAlgorithms` / `HostKeyAlgorithms` / `Ciphers` / `MACs` | Applied to the default algorithm lists in the syntax of §7.2 (both directions together for encryption and MAC); a mistake is `InvalidConfiguration`, naming the host and the reason |
| `PubkeyAcceptedAlgorithms` (old name `PubkeyAcceptedKeyTypes`) | Applied in the syntax of §7.2 to the signature algorithms the library uses for public key authentication by default; if `ssh-rsa` remains in the result, SHA-1 RSA signatures are allowed (`AllowSha1RsaSignatures`) —— the most common line for old servers, `+ssh-rsa`. Other forms are only validated for now |
| `LocalForward` / `RemoteForward` / `DynamicForward` plus `GatewayPorts`, `ExitOnForwardFailure`, `ClearAllForwardings`, `PermitRemoteOpen` | Not connection parameters: started after connecting by `SshConfigFile.StartForwardsAsync`, see §7.3 |
| `AddressFamily` / `BindAddress` / `BindInterface` | The direct TCP dialer only connects to target addresses of that family (`inet` / `inet6`; `any` means no restriction) and connects from the given local address (`BindInterface` takes all addresses of that interface, picking the one of the same family as the target for each attempt). No usable target address is `DnsFailure`; a `BindAddress` that is not an IP address, or an interface that does not exist locally, is `InvalidConfiguration`. Not applied via jump hosts or proxy commands (the local end is not governed by this host's configuration) |
| `HostKeyAlias` | The host key policy looks up and records under the alias instead of the host name, **without the port** (OpenSSH records the alias itself, not `[alias]:port`, even on a non-22 port —— verified black-box against OpenSSH 10.5); the type preference and host key rotation use the alias too. Also used for `%k` |
| `GlobalKnownHostsFile` | Read-only global known_hosts files (possibly several): consulted together with `UserKnownHostsFile` on lookup (`@revoked` and `@cert-authority` count too), while recording only writes our own file; unreadable ones are treated as absent. 〔Decision〕Read only when configured; the system directory's default file is not looked up |
| `IdentityAgent` | Handed to the caller: `SshHostConfig.TryGetIdentityAgent` (`none` → no agent; `SSH_AUTH_SOCK` or unset → the default one; `$VAR` → the variable's value, treated as `none` when unset; a path → `~` and tokens expanded). The library does not create agent credentials for the caller (no implicit fallback, 04 §2.2) |

**Tokens in paths** (shared by the paths of `IdentityFile`, `CertificateFile`, `UserKnownHostsFile` and `ForwardAgent`, `SshHostConfig.Expand`):
`%d` local home directory, `%u` local user, `%h` host (after `HostName` rewriting), `%r` login user, `%p` port, `%n` the name the user typed,
`%l` / `%L` local host name (full / first label), `%C` (SHA-1 of `%l%h%p%r`, lowercase hex), `%j` (`ProxyJump`), `%k` (`HostKeyAlias`, or the host when absent), `%%`.
Unknown tokens are left as they are.

**Two things not handled**: `RequestTTY` —— in this library a shell always has a pseudo-terminal, and running a command without one is a different entry point (`ExecuteAsync`) the caller picks; configuration cannot pick it for them;
the `%i` token (local uid) —— .NET has no managed API for the uid, and calling a platform function for one token is not worth it.
〔Decision〕When `ProxyJump` and `ProxyCommand` both appear, `ProxyJump` takes precedence.
(The rule in `ssh_config(5)` is "the first one to appear wins", but this library's parse result does not preserve the order of appearance across keys;
picking a deterministic one is better than picking one that depends on ordering details.)

〔Decision〕**A `ProxyCommand` from the configuration runs only with the caller's approval** (`SshConfigConnectOptions.ApproveProxyCommand`), for the same reason as `Match exec` (§7.1):
configuration files are often copied from elsewhere, synced in, or given by someone else, and one `Host *` line plus one `ProxyCommand …` line means "run a local program before connecting to any host".
The callback receives an `SshProxyCommandRequest`: the host name and the command line **after expanding `%h` `%p` `%r` `%n`** (expanded for that hop's own host and port), which is what will run.
With no callback, or when it returns `false`, the mapping fails with `InvalidConfiguration` — **it does not silently fall back to a direct connection**: hosts configured with `ProxyCommand`
are often unreachable directly, and connecting directly could bypass a proxy the user set on purpose. When `ProxyJump` takes precedence the command is not used, so nothing is asked.
Callers using `DialerChain.ProxyCommand` directly wrote the command themselves and do not go through this approval.

〔Decision〕Jump chain resolution has a depth limit (8) and detects cycles: a configuration where `a`'s jump host is `b` and `b`'s jump host is `a`
should produce an error, not infinite recursion.

〔Decision〕**The caller's password and keyboard-interactive credentials go only to the final target.** The caller's credentials (`SshConfigConnectOptions.Credentials`) come after `IdentityFile`;
jump hosts get only the public-key credentials among them (keys in the agent, keys in memory), and a jump host's own `IdentityFile` is still read from the configuration.
The caller's password is meant for the target: it used to be handed to every hop, so the target's password was sent to the jump host —
where the jump host's administrator (or whoever has compromised the jump host) could take it. Presenting a public key reveals no secret, and logging in to jump hosts through the agent is the most common usage.

〔Decision〕**With `StrictHostKeyChecking` `ask` or absent, a host key policy supplied by the caller takes precedence over `UserKnownHostsFile` in the configuration.**
Both of those are "interactive": the caller brings its own trust store and prompt UI, and should not be replaced by a separately built policy just because the configuration names a file — which is what used to happen.
`yes` / `no` / `accept-new` are behaviors the configuration explicitly asks for, and are followed as configured.

〔Decision〕**`UserKnownHostsFile none` / `/dev/null` means "no `known_hosts`", not a file path.** They used to be treated as paths:
on Windows that meant reading and writing a file named `none` in the current directory.

### 7.1 Evaluating `Include` and `Match`

〔Decision〕**A `#` starts a comment only when it begins a word and is outside quotes** (the full tokenizing rules are in §7.4): a `#` inside a word is part of the value (`IdentityFile ~/.ssh/id_#work`),
while a trailing comment such as `Port 22 # note` is still removed. 〔History〕Early versions treated a `#` anywhere on the line as a comment, cutting `id_#work` down to `id_`; the rule then became "preceded by whitespace",
but it did not check whether that whitespace was escaped (`a\ #b`) and did not recognize single quotes; corrected on 2026-10-31 together with §7.4.

`Include` is expanded only in `SshConfigFile.LoadAsync` (`Parse` is pure text parsing and does not touch the file system).
One line may list several paths (tokenized per §7.4, so whitespace inside quotes does not separate them: write a path with spaces as `"~/my dir/x"`; 〔History〕the quotes used to be removed before splitting on whitespace, cutting it in two); `~` is expanded; relative paths are resolved against the directory of **the file containing the `Include`**; the last component may contain `*` / `?` wildcards,
and wildcard matches are sorted ordinally — directory enumeration order differs between file systems, and under "first value wins" an undetermined order means an undetermined result.

- 〔Decision〕**Expanded in place, as a conditional include.** The included file's contents land at the position of the `Include` line:
  - settings in the included file before its first `Host` / `Match` land in the block that contains the `Include`;
  - the included file's own `Host` / `Match` blocks are **scoped under the enclosing block's condition**: when the `Include` is inside a `Host` / `Match` block,
    a block from the included file applies only if its own condition **and** every enclosing condition hold (nested `Include`s stack level by level); when the `Include` is outside any block, they are ordinary blocks;
  - once the included file ends, parsing returns to the block that contains the `Include`: settings after the `Include` still belong to that block.

  Reason: `ssh_config` is "first value wins", so where the included contents land decides the result. The whole file used to be parsed first and the included contents appended afterwards:
  a later `Host *` in the main file then beat the host-specific settings in the included file. After switching to in-place expansion two things were still wrong: as soon as the included file opened a new block, the enclosing condition was lost
  (those blocks applied to every host unconditionally); and settings after the `Include` ended up in the included file's last block.
- **Cycle detection looks only at the current include chain** (comparing normalized full paths): including the same file from two `Host` blocks is a normal pattern, not a cycle.
  The depth limit is 16: anything deeper is not expanded, and no error is raised — the rest of the configuration remains usable.
- 〔Decision〕**One load reads at most 256 files** (including the top-level one, `MaxIncludedFiles`); once the budget is spent, further `Include`s are not expanded and no error is raised.
  Cycle detection looks only at the current chain and the depth limit only bounds depth: when N files `Include dir/*` each other, every chain without a cycle is walked,
  which is on the order of N!/(N−k)! expansions (about ten million for 10 files).
- Path arguments and directory entries visited during wildcard expansion share a budget of 4,096 per load. An incomplete directory scan yields no matches, preserving lexical precedence. Cancellation interrupts the scan.
- 〔Decision〕**Only regular files are read, at most 1 MiB each** (`MaxConfigFileBytes`); a larger file is skipped entirely. **The size is checked before opening**:
  device files and FIFOs report a size of 0; `Include /dev/zero` would read forever, and opening a FIFO blocks until someone writes to it —
  the cancellation token cannot reach either case. Anything of size 0 is never opened (a genuinely empty file has no settings anyway). Reading is still capped,
  so a file that grows or is replaced after its size was checked cannot be read without limit.

Each `Match` condition has three outcomes: satisfied, not satisfied, and **cannot be evaluated**. It cannot be evaluated when:

| Condition | When it cannot be evaluated |
| --- | --- |
| An unrecognized condition | Always |
| `canonical` / `final` | Always — this library does no host name canonicalization and has no "final re-parse" pass |
| `exec` | When the caller supplied no `SshConfigMatchContext.ExecEvaluator` (by default no command is ever run); when the command has an unknown token, or a substituted value cannot be safely handed to a shell (see below) |
| `user` / `localuser` | When the context has no remote user name / local user name |

- 〔Decision〕**If any condition cannot be evaluated, the whole block does not apply — negated or not.** "Cannot be evaluated" used to count as "not satisfied", and a leading `!` turned it into "satisfied":
  `Match !exec "…"` applied to every host when commands were not run, which is exactly the case the configuration's author wanted to exclude. Cannot be evaluated means cannot be evaluated; a `!` does not make it true.
- Conditions are ANDed; a `Match` with nothing after it does not apply.
- 〔Decision〕**The `Match exec` evaluator is asynchronous and receives an `SshMatchExecRequest`**: the command as written, the command with `%h %n %r %u %%` expanded by the library (`ExpandedCommand` — run that one),
  and the host and users; the cancellation token is passed along. Substituted values pass the same allow-list as `ProxyCommand` (end of §7); if one is unsafe or a token is unknown, the condition is undecidable and the evaluator is not asked.
  A context with an evaluator is resolved with `ResolveAsync`; the synchronous `Resolve` rejects it outright instead of silently not running it.
  〔History〕It used to be a synchronous `Func<string, bool>` given only the raw command, with no token and no host or user: callers substituting `%h` themselves were back in the CVE-2023-51385 class of problem.
- **`Match host` compares against the host name after `HostName` rewriting** (if an earlier block set `HostName`, that is used, with `%h` replaced by the name the user typed);
  `Match originalhost` and `Host` blocks compare against the name the user typed. `Match host` used to compare against the typed alias every time, so blocks written for the real host name never matched.
- `CreateConnectionOptionsAsync` knows the host name and the local user name when evaluating, so `localuser` is evaluated normally; when `ProxyJump bob@jump` names the jump user, `user` is evaluated normally for that hop.
  The target's remote user is known only after the configuration has been resolved (`User` itself lives in the configuration), so blocks with a `user` condition do not apply to the target; this path runs no commands, so `exec` is always undetermined.
  〔History〕This path used to pass only the host name, so `localuser` could never be evaluated on it.

### 7.2 Algorithm list syntax (`SshAlgorithmSpec`)

The four algorithm lists of `ssh_config` and the host's "custom algorithm lists" in a connection profile share one parser (`SshAlgorithmSpec.Apply` / `ApplyTo`):

| Form | Result |
| --- | --- |
| `+a,b` | Appended after the defaults (names already in the defaults are not repeated) |
| `-a,b` | Removed from the defaults; `*` / `?` wildcards allowed (case-sensitive, as in the protocol) |
| `^a,b` | Moved to the front, with the remaining defaults following in their original order |
| `a,b` | Replaces the list entirely |
| Blank | The defaults as they are |

Names are separated by commas or whitespace; duplicates count once.

〔Decision〕**Which names may be written follows `SshAlgorithmCatalog`.** Implemented names are accepted (including legacy ones that are off by default —— that is exactly how `+ssh-rsa` is used);
mistakes throw `SshAlgorithmSpecException` with a structured reason: `Empty` (no names), `Unknown`, `Unimplemented` (known but not implemented:
CBC, 3des, group1 and the like can never be agreed), `NothingLeft` (everything removed). **A removal entry without wildcards must still be a known name**:
a misspelled `-chacha20-poly1305` (missing `@openssh.com`) removes nothing while the user believes it is off.
〔History〕This parser used to exist only in the host, so these keys had no effect when importing `~/.ssh/config`.

### 7.3 Forwarding keys (`StartForwardsAsync`)

`SshHostConfig.GetForwards()` parses the three keys into structured endpoints (`SshConfigForward`); unlike other keys these three **accumulate**: every line is a forward.
With `ClearAllForwardings yes` the list is empty. The two sides are tokenized per §7.4 (a socket path with spaces is written in quotes and is one side).
Given `onInvalid`, a malformed line is handed to it and the rest are still parsed (what an import wants: one bad line does not spoil the others); without it, the first malformed line throws.

| Form | Meaning |
| --- | --- |
| `8080` / `127.0.0.1:8080` / `[::1]:8080` | Listening port (optionally with an address; IPv6 in brackets) |
| `*:8080` / `:8080` | Listen on all interfaces |
| A side containing `/` | A Unix socket path (the same test ssh uses) |
| `[C:/x.sock]`, `[/run/a:b.sock]` (enclosed in brackets as a whole, with a `/` inside) | The path inside the brackets, as-is (§7.4: when the path has a `:`, this is the only form ssh accepts) |
| `RemoteForward port` (no target) | Remote dynamic forwarding (`07-forwarding.md` §4.6) |
| Port `0` | Assigned by the system (local) or the server (remote); the forwarder reports the actual port |

Mistakes (a missing side, a port out of range, a target without a port, a socket for dynamic forwarding…) are `InvalidConfiguration`, with the original line in the message.

`SshConfigFile.StartForwardsAsync(connection, config, onFailure)` starts them all after connecting and returns the forwarders that started (disposed by the caller):

- 〔Decision〕**All forms are checked first**; if one is wrong, none starts —— that is a configuration error, not "this one failed to start".
- Local / dynamic forwards without a listening address bind to **loopback**, or to all interfaces with `GatewayPorts yes`; `localhost` is loopback, `*` is all interfaces.
  The listening address of a remote forward is passed to the server as-is (`localhost` when omitted).
- The allowlist for remote dynamic forwarding comes from `PermitRemoteOpen`. 〔Decision〕**When the config omits it, it is `any`** (OpenSSH's default): unlike the library API, which requires an explicit list (§4.6),
  a `RemoteForward port` written into the config is itself the config author's explicit choice; `any` / `none` / a list mean what they say.
- 〔Decision〕**`ExitOnForwardFailure yes`: if one forward fails to start, everything already started is torn down and the whole call fails** (`SshForwardException`, `ForwardSetupFailed`, with the line in the message) ——
  scripts and automation need exactly "don't run if a required forward is not up". Without it the failure goes to `onFailure` and the rest start as usual.
- Each side of a remote forward may be a port or a socket (`07-forwarding.md` §4.4): a listen side containing `/` goes into `RemotePortForwardOptions.ListenSocketPath`, a target side containing `/` uses `StartToUnixSocketAsync`.
  Only a target-less `RemoteForward /path` that listens on a socket (remote dynamic forwarding has just the port form) is handled as "this one failed to start" (`Unsupported`). 〔History〕"The server listening on a socket with a local TCP target" and the reverse used to be handled that way too — the library had no entry point for them then.

### 7.4 Tokenizing: quotes, backslashes and comments

> Basis: `ssh_config(5)` says only two things about the syntax —— "Values may optionally be enclosed in double quotes (") in order to represent arguments containing spaces."
> and "‘#’ outside of a quoted string may be used to add a comment to the end of a line."; it mentions neither single quotes nor backslashes.
> The rules below come from **black-box observation** of Win32-OpenSSH (2026-10-31, `ssh -V`: `OpenSSH_for_Windows_9.5p2, LibreSSL 3.8.2`):
> each form was written into a temporary config of its own (`Host t` plus one setting line), and the value printed by `ssh -G -F <temporary config> t`, or the error it reported, was recorded.
> The key observed was mainly `HostKeyAlias` (takes one argument; `ssh -G` prints it lowercased, so the observed forms are all lowercase); paths were also checked with `IdentityFile`, `IdentityAgent`, `UserKnownHostsFile` and `Include` (these print as-is), with the same results.

〔Decision〕**Tokenize the way OpenSSH reads it** (decided by the maintainer on 2026-10-31). The same config read by `ssh` and by this library must yield the same values ——
Windows named pipes and UNC paths are exactly where this went wrong (〔History〕at the end of this section).

**How a line is split**

1. Trailing whitespace (space, tab, carriage return) is removed first: a CRLF file reads the same as an LF one. A trailing `\` does **not** continue the line; the next line is a new line as usual.
2. A line that is empty, or starts with `#`, after removing leading whitespace does not count.
3. The keyword runs up to the first whitespace or `=`; then whitespace is skipped, **at most one** `=`, whitespace again, and the rest is the value.
   `HostKeyAlias=a` and `HostKeyAlias = a` both read as `a`; `HostKeyAlias==a` reads as `=a`; `HostKeyAlias = = a` is two arguments (`=` and `a`).
4. The value is split into words: spaces and tabs outside quotes and not escaped separate words. Two words for a single-argument key make OpenSSH report `extra arguments at end of line`.
5. **Quotes**: both `"…"` and `'…'` are recognized, with the same rules (unlike a shell: backslashes still escape inside single quotes, see the table). The quotes themselves are removed;
   whitespace and `#` inside quotes are ordinary characters; one kind of quote inside the other is ordinary (`'a"b'` reads as `a"b`);
   quotes may appear in the middle of a word and join with what is around them (`a"b c"d` reads as `ab cd`, `"a"'b'` reads as `ab`).
6. **Comments**: a `#` outside quotes that falls at **the start of a word** begins a comment to the end of the line (`a #b` reads as `a`). One inside a word (`a#b`, `"a"#b` read as `a#b`),
   inside quotes, after a `\` (`\#a` reads as `\#a`), or after an escaped space (`a\ #b` reads as `a #b`) is part of the value.
7. **Unbalanced quotes** (including `"C:\dir\"` —— the final `\"` is an escaped quote, so the quote is never closed): OpenSSH reports `invalid quotes`
   and **does not read the config at all** (`terminating, 1 bad configuration options`).
8. **Empty arguments** (`""`, `''`): OpenSSH reports `Missing argument`.

**Backslashes**: only the first three rows of the table (plus the fourth outside quotes) are escapes; every other `\` is kept as-is (`⇥` in the table is a tab).

| Written | Outside quotes | Inside double quotes | Inside single quotes |
| --- | --- | --- | --- |
| `\\` | `\` | `\` | `\` |
| `\"` | `"` | `"` | `"` |
| `\'` | `'` | `'` | `'` |
| `\` followed by a space | one space, not a separator (`a\ b` is one word `a b`) | `\ ` as-is | `\ ` as-is |
| `\` followed by a tab | the `\` stays and the tab still separates (`a\⇥b` is two words, `a\` and `b`) | `\⇥` as-is | `\⇥` as-is |
| `\` followed by anything else (`\x`, `\t`, `\n`, `\#`, `\=`, `\,`, `\%`, `\$`, `\中`) | as-is, the `\` stays (`\t` is not a tab, `\n` is not a newline) | as-is | as-is |
| `\` at the end of the value | the `\` stays (`a\` reads as `a\`) | unbalanced quotes (item 7) | unbalanced quotes |

A run of backslashes pairs up from left to right: `\\\b` reads as `\\b` (`\\` becomes one `\`, `\b` stays), `\\\\b` also reads as `\\b`, and `'\\\\'` reads as `\\`.

**Windows paths therefore read like this** (measured with `ssh -G` of the same version):

| Written in the config | Reads as |
| --- | --- |
| `IdentityFile C:\Users\me\.ssh\id_ed25519` | unchanged —— `\U`, `\m`, `\.`, `\i` are not escapes |
| `IdentityFile "C:\Program Files\k"`, `IdentityFile C:\Program\ Files\k` | `C:\Program Files\k` |
| `IdentityFile \\server\share\k` | `\server\share\k` —— the leading `\\` became one `\` |
| `IdentityFile \\\\server\share\k`, `"\\\\server\share\k"`, `\\\\server\\share\\k` | `\\server\share\k` |
| `IdentityAgent \\.\pipe\openssh-ssh-agent` | `\.\pipe\openssh-ssh-agent` |
| `IdentityAgent \\\\.\pipe\openssh-ssh-agent` | `\\.\pipe\openssh-ssh-agent` |
| `IdentityFile C:\dir\` | `C:\dir\` |
| `IdentityFile "C:\dir\"` | unbalanced quotes; the whole config is rejected |
| `IdentityFile "C:\dir\\"` | `C:\dir\` |

In other words, ordinary hand-written Windows paths (a single backslash followed by a letter, digit or `.`) read unchanged in `ssh`;
**UNC paths and named pipes written with a single leading `\\` are read wrongly by `ssh`** —— they have to be written `\\\\server\share`, `\\\\.\pipe\name` (doubled like this with or without quotes).

**Exception: the raw rest of the line**. The value of `ProxyCommand`, `RemoteCommand`, `LocalCommand` and `KnownHostsCommand` is the raw text after the keyword and separator, to the end of the line:
quotes and backslashes stay as they are, and `#` is not a comment either (`ProxyCommand nc "a b" \\x %h #c` reads as `nc "a b" \\x %h #c`, left to the shell to interpret).
`ssh_config(5)` says "The command string extends to the end of the line" for the first three; for `KnownHostsCommand` it was observed.
Also, 9.5 does not recognize quotes or backslashes in `ProxyJump` and takes only the first word (`ProxyJump "a b"` reads as `"a`, `ProxyJump a\ b` as `a\`).

**Socket paths in forwards** (after tokenizing, a side of `LocalForward` / `RemoteForward` has one more layer of reading; measured with `ssh -G` of the same version, "reads as" is the side it prints):

| Written (the side after tokenizing) | Reads as |
| --- | --- |
| `/tmp/x.sock` | `/tmp/x.sock` —— a side containing `/` is a socket |
| `C:/x.sock`, `"C:/x.sock"`, `C:/Users/me/x.sock`, `/C:/x.sock`, `//?/C:/x.sock` | `Bad forwarding specification`, **the whole config is rejected** —— the `:` is taken as the host / port separator |
| `C:\x.sock`, `"C:\Users\x.sock"`, `[C:\Users\x.sock]`, `\\?\C:\x.sock` | the same (none of these has a `/`) |
| `/tmp/a:b.sock`, `/run/a:b.sock` (the server side alike) | the same |
| `[C:/x.sock]`, `[c:/x.sock]`, `[C:/Users/me/x.sock]`, `"[C:/my dir/x.sock]"`, `[/tmp/a:b.sock]` | the path inside the brackets, as-is |
| `[/tmp/a\b.sock]`, `"[C:/a\b.sock]"` | `/tmp/a\b.sock`, `C:/a\b.sock` —— backslashes inside brackets stay |
| `/tmp/a\b.sock`, `C\:/x.sock`, `/tmp/a\:b.sock` | `/tmp/ab.sock`, `C:/x.sock`, `/tmp/a:b.sock` —— outside brackets a `\` escapes the next character |
| `[C:/a]b.sock]`, `[C:/a\]b.sock]` | error —— no further `]` inside the brackets |
| `[x.sock]` | error (no `/` inside the brackets) |
| `[C:/x.sock]:80` | read as the TCP `[host]:port` form and printed as `[C:/x.sock]:80` —— not a socket |
| `~/x.sock`, `./x.sock`, `/c/Users/x.sock` | as-is (contains `/`, no `:`) |

The local target side of `RemoteForward` reads the same way (`RemoteForward /var/run/r.sock [C:/x.sock]` reads as `/var/run/r.sock C:/x.sock`; without the brackets the whole config is rejected too).

**What this library does**

- 〔Decision〕**Parsing follows the rules above**: the patterns of `Host`, the conditions and arguments of `Match`, the paths of `Include` and the value of every setting all go through the same tokenizer.
  `SshHostConfig.First` / `All` return the tokenized value with quotes and escapes removed (several arguments joined by one space; the four command keys above are raw text);
  `SshConfigBlock.Settings` stores the raw text after the keyword (comment removed). Places that use several arguments —— `UserKnownHostsFile`, `GlobalKnownHostsFile`,
  `SetEnv` (`SetEnv A="x y"` sets `A=x y`), `SendEnv`, `PermitRemoteOpen` and the three forwarding keys (§7.3) —— take them word by word, so a quoted path with spaces is one word.
- 〔Decision〕**A line with unbalanced quotes does not count**, instead of the whole config being rejected as OpenSSH does: this library's parser has never let one bad line make the whole config unusable
  (the same as when an `Include` cannot be read), but it does not guess at a half-read value either. If that line is a `Host` / `Match`, it opens a block that matches no host ——
  skipping just that line would drop the settings below it into the previous block (often `Host *`), applying them to every host; if it is an `Include`, it is not expanded.
  **Skipped lines are reported to the caller**: `SshConfigFile.LoadAsync`'s `onSkippedLine` receives an `SshConfigSkippedLine` (the file's full path, the line number and the text, including lines in `Include`d files) ——
  the same config is unusable in `ssh` altogether, so the caller must be able to tell the user (the host's import preview says so on every row). The plain-text `Parse` does not report.
- 〔Decision〕**A socket side of a forward may use the bracket form** (`SshConfigForward`): enclosed in brackets as a whole with a `/` inside, the content is the path as-is, matching the observation above;
  something like `[::1]:8080`, followed by a port, is still IPv6. 〔Limitation〕The backslash escape outside brackets (`C\:/x.sock`) is not followed: it is very rare in hand-written configs,
  and it is read as-is as `C\:/x.sock` (on import the host finds it is not a full path and skips it as "a path unusable on this machine", with a note).
- 〔Decision〕**`ProxyJump` uses the general tokenizer**, not 9.5's "first raw word": valid jump specs (`[user@]host[:port]`, comma separated) contain no quotes, backslashes or whitespace,
  so the two readings differ only on values that are invalid anyway; it is not worth a rule of its own.
- 〔Decision〕**Writing one argument** (`SshConfigFile.TryFormatArgument`, used by the host's ssh_config export): write it so that both this library and `ssh` read back the original value,
  changing nothing that need not change ——
  - **in a run of two or more backslashes, each is written twice** (`\\.\pipe\x` becomes `\\\\.\pipe\x`, `\\server\share\k` becomes `\\\\server\share\k`);
    a single backslash immediately followed by `"` or `'`, or at the end of a value that gets quoted, is also written twice; **any other single backslash is written as-is** ——
    `C:\Users\me\.ssh\id_ed25519` comes out unchanged, and older readers with different rules read it correctly too.
  - `"` and `'` get a `\` in front.
  - A value with a space, a tab or `#`, one starting with `=`, or an empty one is enclosed in double quotes as a whole (inside double quotes `\ ` stays as-is, so backslashes in a path with spaces need nothing extra).
  - A value containing a line break (`\r`, `\n`) or NUL cannot be written —— one ssh_config line cannot hold it, and forcing it in would turn the next line into another setting —— so `false` is returned and the caller decides what to do.
  - Values written by these rules (named pipes, UNC, ordinary Windows paths, paths with spaces and with a trailing backslash, values with quotes) were each read back with `ssh -G` of the version above and matched the original.
- 〔Decision〕**When the host exports forwards, socket sides follow the observation above**: if the local side is a Windows drive path, its `\` become `/` first (`C:\Users\me\a.sock` and `C:/Users/me/a.sock`
  are the same file on Windows, and ssh treats only a side containing `/` as a socket); a path containing `:` or `\` (local or server side) is enclosed in brackets as a whole; anything else is written as-is.
  A path that would also contain `]` inside the brackets cannot be written, and that forward becomes an explanatory comment. 〔History〕Before 2026-10-31 `C:/x.sock` was written as-is: Win32-OpenSSH reported `Bad forwarding specification`,
  and once the exported file was `Include`d into `~/.ssh/config` as the manual suggests, `ssh` could not start for any host.

〔History〕Before 2026-10-31 this library recognized only double quotes, removed them only when they enclosed the whole value, and recognized neither single quotes nor backslashes:
`IdentityAgent \\.\pipe\x` read as `\\.\pipe\x` while `ssh` read `\.\pipe\x` —— the host exported named pipes as-is, `ssh` could not use them, and this library read them back "fine", so nothing looked wrong;
`UserKnownHostsFile "C:\a b\kh"` had its quotes removed and was then split on the space, leaving only `C:\a`; the second pattern of `Host x "t"` kept its quotes; the `#` in `'a #b'` was taken for a comment.

### BatchMode: do not prompt

Per [ssh_config(5)](https://man.openbsd.org/ssh_config.5#BatchMode), resolve the first matching `BatchMode yes|no` independently for the target and each jump host; the default is `no`. With `yes`, do not invoke callbacks requiring a human answer, including host key confirmation, key passphrases, password changes and keyboard-interactive prompts. Never relax host verification because nobody is there to confirm. Non-prompting credentials remain eligible; an encrypted key that cannot be unlocked does not preclude later credentials. If none works, report normal authentication failure. Console redirection is not an input to this option.
