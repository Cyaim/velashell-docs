# 04 · 认证

> 规范依据：RFC 4252（Authentication Protocol）；RFC 4256（keyboard-interactive）；
> RFC 8332（rsa-sha2-*）；RFC 8308（Extension Negotiation / `server-sig-algs`）；
> RFC 4462（GSS-API）；OpenSSH `PROTOCOL.certkeys`、`PROTOCOL.agent`。
>
> 对应实现：`Auth/`（L7）。
>
> **本文件里最重要的两节是 §3.3（部分成功）与 §6（keyboard-interactive）。**
> 它们合起来就是 2FA / OTP 能不能用 —— 而这正是我们决定自己实现 SSH 库的头号动因之一。

---

## 一 总览

```mermaid
sequenceDiagram
    participant C as 客户端（我们）
    participant S as 服务端

    Note over C,S: KEX 完成，加密已建立

    C->>S: SSH_MSG_SERVICE_REQUEST "ssh-userauth"
    S->>C: SSH_MSG_SERVICE_ACCEPT "ssh-userauth"

    opt 服务端支持 RFC 8308
        S->>C: SSH_MSG_EXT_INFO（含 server-sig-algs）
    end

    C->>S: USERAUTH_REQUEST · method = "none"
    S->>C: USERAUTH_FAILURE · 可继续的方法列表
    Note over C: 这一步的目的不是认证，<br/>是问出「这台机器接受哪些方法」

    opt 服务端有横幅
        S->>C: SSH_MSG_USERAUTH_BANNER
    end

    loop 按 §2 的调度顺序逐个方法尝试
        C->>S: USERAUTH_REQUEST · method = X
        alt 成功
            S->>C: USERAUTH_SUCCESS
        else 部分成功（§3.3）
            S->>C: USERAUTH_FAILURE · partial_success = true
            Note over C: 这一步**成功了**，<br/>但还要再走一种方法
        else 失败
            S->>C: USERAUTH_FAILURE · partial_success = false
        end
    end

    Note over C,S: SUCCESS 之后进入 ssh-connection 服务
```

---

## 二 方法调度

### 2.1 `none` 探测

**总是先发一次 `none`。** 它几乎总会失败，但 `USERAUTH_FAILURE` 里带回
**服务端愿意接受的方法列表** —— 这是唯一能问到这份清单的途径。

〔注意〕`none` 也可能**成功**（服务端配置了无认证）。必须正确处理这种情况，
不能假设它一定失败。

### 2.2 调度规则

〔决策〕**按使用者给出的凭据顺序尝试，但过滤掉服务端不接受的方法。**

```
候选 = 使用者配置的凭据（有序）
可用 = 服务端在最近一次 FAILURE 中给出的方法列表

重复扫描:
    for 凭据 in 候选（每次扫描都从头开始）:
        if 凭据已经试过: 跳过（每条凭据至多试一次，第 4 条）
        if 凭据.Method not in 可用: 跳过（记录「因服务端不接受而跳过」，不算试过）
        if 凭据.Method ≠ publickey 且该方法已失败 N 次: 跳过（第 3 条）
        结果 = 尝试(凭据)
        if 结果 == Success: 完成
        if 结果 == PartialSuccess: 刷新「可用」，结束本次扫描、从头再扫（§3.3）
        if 结果 == Failure: 刷新「可用」，继续
直到某次扫描走完都没有出现 PartialSuccess
抛 AuthenticationMethodExhausted，附上逐条尝试记录
```

**四个〔决策〕**：

1. **使用者配置的凭据列表就是全部，不做任何隐式回退。**
   不自动读 `~/.ssh/id_*`，不自动连 ssh-agent，除非使用者显式加了对应凭据。

   理由：隐式回退在桌面客户端里是实打实的问题 —— 用户在界面上选了「密码」，
   库却先拿某把默认私钥去试，于是服务器日志里出现莫名其妙的失败记录；
   Windows 上 `SSH_AUTH_SOCK` 常指向 msys/WSL 的 Unix 套接字，
   自动连 agent 每次都撞一发异常。**要用默认密钥或 agent，显式把它们加进凭据列表即可**：
   私钥文件用 `SshPrivateKeyFile.LoadAsync` 读出签名器、包成 `PublicKeyCredential`；
   agent 用 `SshAgentClient.GetCredentialsAsync` 取回一组 `PublicKeyCredential`（每把钥一条）。
   一两行的事，但那是使用者的显式决定。

2. **跳过的原因必须记录下来。** `AuthenticationMethodExhausted` 的异常里
   带一张逐条表：哪些试了、结果如何；哪些**因为服务端不接受而没试**。
   没有这张表，「skipped: publickey」这种信息就只存在于日志里，
   而用户看到的是一句「用户名或密码不正确」。

3. **失败次数上限只管 `password` 与 `keyboard-interactive`**：同一次认证里某个方法累计失败 N 次
   （〔决策〕N = 3，`SshAuthenticator.MaxFailuresPerMethod`）后，排在后面的同方法凭据不再尝试，
   记成 `SkippedNotOffered`，`Detail` 写明「在这次认证里已经失败 N 次」。密码经 keyboard-interactive 作答（§6.5）时
   计在 `keyboard-interactive` 名下。这两种方法的重试是对**同一个秘密**的反复猜测，
   服务端通常也有自己的计数，撞满会被临时封禁。

   〔决策〕**`publickey` 不受这个上限约束。** 每把钥是不同的凭据，各自只试一次。
   曾经它也按「失败 3 次就停」算 —— agent 里有五把钥、对的是第四把时，第四把永远轮不到，
   那台机器就永远登不上。公钥的总次数交给服务端自己的 `MaxAuthTries`：撞满时服务端断开连接（§9）。
   钥多的时候，把对的那把排在前面。

4. **部分成功之后从头再扫一遍。** 部分成功（§3.3）之后服务端的可用方法列表变了，
   之前因方法「当时不被接受」而跳过的凭据，要按新列表**再给一次机会**。
   典型场景是 `AuthenticationMethods publickey,password`：服务端起初只报 `publickey`，
   排在前面的口令凭据被跳过；公钥那一步通过之后服务端才开放 `password`。
   曾经循环只走一遍，那条口令凭据再也轮不到，认证以「凭据试完了」失败，而使用者明明两样都配了。

   〔决策〕**重扫只捡回「因方法不被接受而跳过」的凭据，每条凭据至多真正尝试一次。**
   试过的 —— 不论结果是部分成功、失败还是 `SkippedNoMaterial` —— 不再试：同一把钥、同一个口令
   换个时机也不会变成对的，再试只是白耗服务端的 `MaxAuthTries`。每次重扫都由一条新凭据的部分成功触发，
   所以扫描次数不会超过凭据条数。代价是同一条凭据可能在尝试记录里留下多条「跳过」，每次扫描一条。

〔决策〕**凭据只有库里的几种：`PasswordCredential`、`PublicKeyCredential`、`KeyboardInteractiveCredential`、`GssApiCredential`（§10）。**
`SshCredential` 的构造函数是 `private protected`，库外写不出子类 —— 曾经能写、也能放进凭据列表，认证器不认识，
把它当成「取不到材料」静默跳过：一条永远不会生效的凭据，没有任何提示。`none` 探测（§2.1）由认证器自己发，
`NoneCredential` 是内部类型；它曾经公开，放进列表也只会被跳过。

### 2.3 `USERAUTH_REQUEST` 的通用字段

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `byte` | `SSH_MSG_USERAUTH_REQUEST` = 50 |
| 2 | `string` | 用户名（**UTF-8**） |
| 3 | `string` | 服务名，恒为 `"ssh-connection"` |
| 4 | `string` | 方法名 |
| 5+ | 方法相关 | 见各节 |

〔注意〕**用户名在每个请求里重复出现，且必须始终相同。**
RFC 4252 §5 允许中途改用户名，但服务端行为未定义 —— 我们**禁止**这么做。

---

## 三 `USERAUTH_FAILURE` 与部分成功

### 3.1 字段表

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `byte` | `SSH_MSG_USERAUTH_FAILURE` = 51 |
| 2 | `name-list` | 可继续的认证方法 |
| 3 | `boolean` | `partial_success` |

### 3.2 方法列表的语义

这是**「接下来可以用哪些方法」**，不是「这台机器支持哪些方法」。
它会随认证进度变化 —— 部分成功之后，列表通常会缩小到剩下的那一种。

**每次收到 `FAILURE` 都要用新列表覆盖旧的**，不要合并、不要只取第一次。

### 3.3 部分成功 —— 2FA 的协议表达

> **`partial_success == true` 意味着这一步认证成功了。**

服务端在说：「你这一步过了，但我还要求你再过一种方法。」
多因素认证（公钥 + OTP、密码 + OTP）在 SSH 里就是这么表达的 ——
**没有单独的「2FA 报文」**。

**把 `partial_success = true` 当成失败处理，是 2FA 支持最常见、也最隐蔽的实现错误。**
症状是：用户输对了密码、也输对了动态码，但客户端在第一步之后就把这条凭据判死，
接着去试下一条（通常没有了），最后报「认证失败」。

正确处理：

```
收到 FAILURE(partial_success = true):
    记录「方法 X 已通过」
    刷新可用方法列表
    **不要**把这条凭据标记为失败，也不要计入失败计数
    回到凭据列表开头，按新列表重新挑（§2.2 第 4 条）
```

〔决策〕**部分成功后，允许同一个凭据类型再次出现。**
例如服务端要求「publickey 两次，两把不同的密钥」—— 这在高安全环境里是真实配置。
允许的是同一**类型**的另一条凭据；同一条凭据不会试第二次（§2.2 第 4 条）。

### 3.4 认证尝试记录

每一次尝试（包括跳过）都记一条 `SshAuthAttempt`；成功时整张表在 `SshAuthenticationResult.Attempts` 里，
失败时在 `SshAuthenticationException.Attempts` 里：

| 字段 | 内容 |
| --- | --- |
| `Method` | 方法名 |
| `CredentialLabel` | 使用者给凭据起的名字（如私钥路径），**不含任何密钥材料** |
| `BridgedCredentialLabel` | 口令凭据改走 keyboard-interactive 时，原来那条凭据的标签；`CredentialLabel` 此时是它加「（经 keyboard-interactive）」。别的时候为 `null` |
| `Outcome` | `Success` / `PartialSuccess` / `Failure` / `SkippedNotOffered` / `SkippedNoMaterial` |
| `ServerOfferedAfter` | 这一步之后服务端给出的方法列表 |
| `Detail` | 拼好的中文说明（给日志与诊断面板），例如「私钥文件读不出来」「服务端不接受这把公钥」；证书被拒时的线索见 §4.5。结构化出处在 `Details` |
| `Details` | `SshAuthDetail` 的列表：每条是 `Kind`（`SshAuthDetailKind`）加参数，种类与参数见下表 |
| `SignatureAlgorithm` | `publickey` 这一步用的签名算法（降级重试过的记重试那一个）；别的方法、没签就跳过的为 `null` |

它的存在理由很具体：**要让「这台机器需要动态码」和「密码打错了」在 UI 上能区分开。**

〔决策〕**界面按 `Details` 的种类与参数用自己的语言拼，不解析 `Detail`。** `Detail` 由 `Details` 拼成：第一段照写，后面的用全角括号括起来接上，
证书线索合成一段、用「；」隔开。参数是原值 —— 来自服务端或证书的文本（服务端原话、Key ID、主体、算法名）没有清洗，摆上界面之前由使用者清洗
（宿主过 `PeerText.Sanitize`，与 `SftpException.ServerMessage` 同一口径）。零值 `Unknown` 表示「没归类」，库自己不产生。

| 种类（`SshAuthDetailKind`） | 用到的参数 |
| --- | --- |
| `ServerAccepts` | `Methods` |
| `MethodNotOffered` | `Methods` |
| `MethodFailureLimit` | `Method`、`Count` |
| `PublicKeyNotAccepted` | — |
| `PasswordChanged` / `PasswordChangeFailed` / `PasswordChangeNotConfigured` | — |
| `NewPasswordRejected` | `Count`、`ServerText` |
| `NewPasswordNotProvided` | — |
| `CredentialFailed` | `Error` |
| `NoUsableSignatureAlgorithm` | `KeyType` |
| `Sha1Fallback` | `Algorithm`、`FallbackAlgorithm` |
| `Sha1Signature` | `Algorithm` |
| `CertificateExpired` / `CertificateNotYetValid` | `KeyId`、`Time` |
| `HostCertificateForLogin` | `KeyId` |
| `PrincipalNotListed` | `Principals`、`UserName` |
| `GssApiUnavailable` / `GssApiExchangeFailed` | `Error`（§10.9） |
| `GssApiServerError` | `ServerText`（§10.9） |
| `GssApiMechanismRefused` / `GssApiProtectionUnavailable` | —（§10.9） |

〔决策〕**`SkippedNoMaterial` 只记「凭据自己出的问题」**：取口令的回调、keyboard-interactive 的应答回调、
签名器（本地私钥、agent、外部签名）抛出的异常 —— 包括 agent 拒签这类库自己的异常类型。
这些调用都发生在**没有请求在途**的时刻（发请求之前，或读完上一个应答之后），
跳过它、接着发下一条凭据的请求不会让应答错位。

**其余一律照实抛出，不许当成跳过**：连接中断（包成 `ClosedByPeer`）、服务端报文格式非法（包成 `ProtocolError`）、
横幅回调抛出的异常（原样交还，不归成连接断开，见 [08 §2.1](08-failures.md)）。它们发生时请求往往已经发出、应答还没读 —— 当成「跳过」接着试下一条，
下一条凭据读到的就是上一条的应答；服务端其实已经认证通过，客户端却报「所有方法都失败」。
取消（`OperationCanceledException`）同样不当成跳过：调用方的令牌触发的照实抛出；调用方的令牌与认证计时器都没触发的，
是回调自己不连了（用户在口令框、动态码框上点了「取消」）—— 连接以 `Aborted` 结束，并先发 `DISCONNECT(AUTH_CANCELLED_BY_USER)`
（[08 §2.1](08-failures.md)）。

---

## 四 `publickey`（RFC 4252 §7）

### 4.1 两段式：先问后签

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端

    Note over C: 阶段一：只问「你认这把公钥吗」（不签名）
    C->>S: USERAUTH_REQUEST · publickey · has_signature=false ‖ alg ‖ pubkey
    alt 服务端认这把钥
        S->>C: USERAUTH_PK_OK（60）· alg ‖ pubkey
    else 不认
        S->>C: USERAUTH_FAILURE
        Note over C: 直接换下一把，**不必动用私钥**
    end

    Note over C: 阶段二：真正签名
    C->>S: USERAUTH_REQUEST · publickey · has_signature=true ‖ alg ‖ pubkey ‖ signature
    S->>C: SUCCESS / FAILURE
```

〔决策〕**当私钥在本地且已解密时，跳过阶段一，直接签。**
省一个 RTT，代价是服务端不认这把钥时白签一次（本地计算，很便宜）。

〔决策〕**当签名要走外部（ssh-agent / PKCS#11 / HSM / KeyVault）时，必须走阶段一。**
理由：外部签名可能要用户按硬件键、输 PIN、走网络。为一把服务端根本不认的密钥
去打扰用户或发一次网络请求是不可接受的。

这条区分由 `ISshSigner.IsLocalAndCheap` 表达。

〔决策〕**`PK_OK` 回显的必须是我们问的那一把**（RFC 4252 §7：算法名与公钥 blob 都取自请求）：公钥 blob 对不上是 `ProtocolError` ——
签下去的会是服务端没认过的那一把；算法名除了请求里的那个，也认这把钥自己的类型名（`rsa-sha2-256` 的请求回显成 `ssh-rsa`），
说的是同一把钥，签名算法照我们选的。〔历史〕早期回显什么都不看。

〔决策〕**服务端对探测直接回 `SUCCESS`（不合规，个别实现会这样）就算认证完成**，不再签名、也不再试下一条凭据 ——
RFC 4252 §5.1 说成功之后的认证请求一律忽略。〔历史〕早期记成「不接受这把公钥」、接着发下一条请求，一直等到认证超时。

〔决策〕**钥在 ssh-agent 里时，签名之前先向 agent 声明会话**（`session-bind@openssh.com`，`is_forwarding = false`，
`07-forwarding.md` §7.4）。agent 靠它执行 `ssh-add -h` 给钥加的目的地约束 —— 不声明的话，真实的 OpenSSH agent
拒绝用受约束的钥签名。同一条 agent 连接上只声明一次（只在真要签名时才发：探测没过的钥用不着）；
agent 不支持声明时照常签名，这一步本身不会让认证失败。证书签名器背后是 agent 的钥时同样要声明。

### 4.2 请求字段

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1–4 | | 通用（§2.3），方法名 `"publickey"` |
| 5 | `boolean` | `has_signature` |
| 6 | `string` | 公钥算法名 |
| 7 | `string` | 公钥 blob |
| 8 | `string` | 签名（仅 `has_signature = true` 时） |

### 4.3 签名输入 —— 必须逐字节精确

被签名的数据是：

```
string    session_id          ← §03 4.3，不是当前的 H
byte      SSH_MSG_USERAUTH_REQUEST (50)
string    user name
string    "ssh-connection"
string    "publickey"
boolean   TRUE
string    公钥算法名
string    公钥 blob
```

**三个要点**：

1. 第一项是 `session_id`（**首次** KEX 的 `H`），**按 `string` 编码**（带 4 字节长度前缀）。
2. 从第二项起，内容与实际发送的 `USERAUTH_REQUEST` 报文**逐字节相同**。
   因此实现上最稳的写法是：**先把请求报文的载荷拼出来，再在前面拼上
   `string session_id`，整体交给签名器** —— 而不是分两处各拼一遍。
   分两处拼是这里出错的唯一原因。
3. `boolean TRUE` 必须发 `0x01`。

### 4.4 RSA 的签名算法选择（RFC 8332）

`ssh-rsa` 用 SHA-1，已被广泛弃用。`rsa-sha2-256` / `rsa-sha2-512` 是替代。
问题在于：**同一把 RSA 密钥可以用三种签名算法，而客户端无从知道服务端接受哪种**
—— 除非服务端发了 `server-sig-algs`。

规则：

| 情况 | 我们用什么 |
| --- | --- |
| 收到 `server-sig-algs`（§7） | 取其中我们支持的、优先级最高的（`rsa-sha2-512` > `rsa-sha2-256` > `ssh-rsa`） |
| 收到 `server-sig-algs`，但其中没有我们能用的 | 〔决策〕仍用我们自己的第一偏好（`rsa-sha2-512`）。宣告不完整的服务端确实存在，试错的代价只是一次多余的往返 |
| 未收到 `server-sig-algs` | 〔决策〕先试 `rsa-sha2-512`；若被拒（探测或签名请求回 `FAILURE`），**降级重试一次** `ssh-rsa`（仅当使用者允许 SHA-1；证书同理降到 `ssh-rsa-cert-v01@openssh.com`） |

〔决策〕**降级默认关闭**（`AllowSha1RsaSignatures = false`）。
理由：无条件降级会把 Terrapin 那类降级攻击的收益还回去。
需要连老服务器的人显式打开 —— 最需要它的恰恰是不发 `server-sig-algs` 的老服务器，所以上表第三行的重试不可少。
降级重试时，尝试记录（`SshAuthAttempt.Detail`）写明「`rsa-sha2-512` 被拒后降级为 `ssh-rsa`（SHA-1）重试」，结构化为 `Sha1Fallback`（§3.4）。
〔决策〕**每一步 `publickey` 都把用的签名算法记进 `SshAuthAttempt.SignatureAlgorithm`**；没有降级、直接挑中 SHA-1 的
`ssh-rsa`（`server-sig-algs` 里能用的只有它，或这把钥只给得出它）时，`Detail` 也写一笔「用的是 SHA-1 签名」（`Sha1Signature`）。
只剩被禁用的 SHA-1 `ssh-rsa`、一个算法都挑不出时，这条凭据按「材料有问题」跳过（`SkippedNoMaterial`），记 `NoUsableSignatureAlgorithm`，什么都不发。
〔历史〕早期只有降级重试才进记录，直接选中 SHA-1 时记录里看不出来。

〔注意〕**判断「是不是 SHA-1」之前先去掉证书后缀**（`SshPublicKey.StripCertificateSuffix`）。
RSA 证书（§4.5）的三个算法名是 `rsa-sha2-512-cert-v01@openssh.com`、`rsa-sha2-256-cert-v01@openssh.com`
与 `ssh-rsa-cert-v01@openssh.com`，最后一个同样是 SHA-1 签名，`AllowSha1RsaSignatures = false` 时
与 `ssh-rsa` 一样被滤掉。只比对 `ssh-rsa` 这个名字的话，拿 RSA 证书登录、服务端的 `server-sig-algs`
又只列了 `ssh-rsa-cert-v01@openssh.com` 时，SHA-1 照样会被挑出来用 —— 开关形同虚设。

〔决策〕**证书与 `server-sig-algs` 比对时也去掉后缀**（原样列出带后缀的名字也认）：`server-sig-algs` 列的是签名算法（RFC 8308 §3.1），
证书的签名算法就是不带后缀的那个。〔历史〕早期只按原样比，证书永远比不中、永远取第一偏好 ——
只认 `rsa-sha2-256` 的服务端照样收到 512，允许 SHA-1 时只认 `ssh-rsa` 的服务端也收不到 SHA-1。

〔注意〕公钥 blob 里的类型串**永远是 `"ssh-rsa"`**，与签名算法名无关（§03 5.1）。

### 4.5 证书认证（OpenSSH `PROTOCOL.certkeys`）

证书认证**不是**另一种方法，仍然是 `publickey`，只是：

- 算法名是 `ssh-ed25519-cert-v01@openssh.com` 之类；
- 「公钥 blob」位置放的是**整个证书**；
- **签名仍然由对应的私钥产生**，证书只是 CA 的背书。

因此实现上它完全复用 §4.1–§4.4 的路径，只多一件事：
把证书文件与私钥配对。〔决策〕**配对由使用者显式完成**：`OpenSshCertificate.LoadAsync` 读证书，
`SshCertificateSigner.Create(证书, 私钥签名器)` 把两者合成一个签名器，再包成 `PublicKeyCredential`。
`Create` 当场核对证书与私钥是不是一对，配错了立刻报 —— 否则表现只是服务端一句 `Permission denied`，
与「CA 不被信任」「主体不匹配」分不开。库**不会**去私钥旁边找同名的 `id_*-cert.pub`，
与 §2.2 第 1 条一致：不读使用者没点名的文件。
私钥签名器默认交进来就归合成的签名器，释放它时一并释放（清零）；同一把私钥还要单独用、或者配别的证书时传 `ownsSigner: false`。
`InMemorySshSigner.FromRsa` / `FromEcdsa` 对交进来的 `RSA` / `ECDsa` 同理（`ownsKey`），`SshAgentClient.FromStream` 对流同理（`ownsStream`）。

〔决策〕**客户端不校验自己证书的有效期。** 那是服务端的职责；
本地校验只会在时钟不同步时制造假阴性。〔决策〕**证书被拒时，把本地看得出的事实放进 `SshAuthAttempt.Detail`**
—— 认证失败时这是头号线索：按本机时钟已过期 / 还没生效（带 Key ID 与时刻，话里带着「按本机时钟」）、是主机证书、
登录用户不在 principals 里（列出证书签给了谁；principals 为空表示对所有用户有效，不算）。只在被拒之后写，不在本地拦着不发。
四种线索在 `Details` 里分别是 `CertificateExpired` / `CertificateNotYetValid` / `HostCertificateForLogin` / `PrincipalNotListed`（§3.4）。
agent 里的证书身份（签名器只交得出 blob）同样从 blob 解出证书来看。
〔历史〕早期认证器不看证书，`Detail` 里没有这些；要在界面上说「证书过期了」得使用者自己拿 `IsTimeValid` 判断。
有效期仍由 `OpenSshCertificate.ValidBeforeTime` / `IsTimeValid` 交给使用者。
换算成时刻的那两个属性不会因为 9999 年以后的值抛异常（规则同 [03 §5.5](03-key-exchange.md)）。

**agent 里的证书。** `ssh-add` 加 `id_*` 时会顺手把同名的 `id_*-cert.pub` 一起加进去，
所以 agent 的身份列表里常有 `*-cert-v01@openssh.com` 类型的条目。

〔决策〕**agent 里的证书作为证书身份列出，可以直接用来认证。**
`SshAgentClient.ListIdentitiesAsync` 用 `SshPublicKey.Decode` 解析每条身份（wire 字节用 `Decode`，`Parse` 留给文本），它认得证书 blob
（`IsCertificate = true`）；`GetCredentialsAsync` 把证书身份与普通钥一样包成 `publickey` 凭据。
出示的是整张证书，签名仍由 agent 用证书里那把钥来做 —— 签名请求里带的也是那张证书的 blob，与 agent 列出的一致。
曾经它（当时叫 `Parse`）不认证书，而列表只跳过特定几种异常：agent 里只要有一张证书，整个列表就解析失败，
agent 认证、agent 转发、自动加钥三条路一起断。

〔决策〕**解析不了的身份只跳过那一条。** 格式坏掉的证书、本库不支持的证书类型
（证书里的钥只认 Ed25519、ECDSA P-256/384/521 与 RSA；FIDO 的 `sk-*`、`ssh-dss` 都不认），
与不认识的普通钥（`ssh-dss`、厂商私有类型）一样，跳过即可（FIDO 的 `sk-*` 普通钥认得，见 §4.7） —— 为其中一条报错等于让整个 agent 用不了。

〔注意〕**RSA 证书的签名请求要按去掉证书后缀的算法名设标志位**（`SshAgentClient.SignAsync`）。
agent 协议里 RSA 用哪种 SHA-2 靠 `SSH_AGENT_RSA_SHA2_256` / `SSH_AGENT_RSA_SHA2_512` 标志位表达，
不带标志位就是 SHA-1。证书的算法名是 `rsa-sha2-512-cert-v01@openssh.com`，直接拿它去比 `rsa-sha2-512`
对不上，标志位就空着，agent 签出来的是 SHA-1 的 `ssh-rsa` —— 与请求里声明的算法不符，
而且正是 §4.4 默认要禁掉的那一种。

〔决策〕**agent 签回来的签名要核对算法名**：与请求的（去掉证书后缀）不一致就不交出去，报 `SshAgentException`（`Unsupported`，种类 `SignatureAlgorithmMismatch`，两个算法名在 `RequestedAlgorithm` / `SignedAlgorithm`，后者来自 agent、未清洗），
这条凭据按「材料有问题」跳过（§3.4）。不认 SHA-2 标志位的老 agent 会照旧回一个 `ssh-rsa` 签名：曾经原样交出去，
认证器当 `rsa-sha2-512` 发给服务端，用户只看到 Permission denied，`AllowSha1RsaSignatures = false` 的意图也被悄悄绕过。

〔决策〕**证书的指纹就是证书里那把钥的指纹**（`SshPublicKey.Sha256Fingerprint` / `Md5Fingerprint`），
与 `ssh-keygen -l` 对证书显示的一致。按整张证书的 blob 算的话，每次重签指纹都会变，
而用户拿去对照的永远是那把钥。因此同一把钥的普通身份与证书身份在列表里显示同一个指纹，这是对的。

### 4.6 私钥文件

从同一个已打开的文件最多读取 1 MiB 密钥数据，额外探测一个字节以判断是否超限。私钥超限时报告 `KeyFormatInvalid`。直接传入文本时，上限为 1,048,576 个 UTF-16 代码单元。

本地私钥由 `SshPrivateKeyFile.LoadAsync` / `Parse` 读入，按文件头认格式。密钥类型支持 Ed25519、RSA、
ECDSA P-256/384/521。〔决策〕ECDSA 的曲线**按曲线本身（OID）认**，不按位数：PKCS#8 / SEC1 能装任意曲线，
secp256k1、brainpoolP256r1 也是 256 位 —— 曾经被标成 `nistp256` 交给服务端，签名验不过，症状只是「不接受这把公钥」。
三条 NIST 曲线以外的报 `Unsupported`。

| 格式 | 文件头 | 加密 | 谁来解 |
| --- | --- | --- | --- |
| OpenSSH（`openssh-key-v1`，OpenSSH 7.8 起 `ssh-keygen` 的默认） | `BEGIN OPENSSH PRIVATE KEY` | 不加密；或 `bcrypt` KDF + `aes{128,192,256}-ctr`、`aes{128,192,256}-cbc`、`aes{128,256}-gcm@openssh.com`、`chacha20-poly1305@openssh.com` | 本库 |
| PuTTY `.ppk` v2 / v3 | `PuTTY-User-Key-File-2` / `-3` | 不加密；或 `aes256-cbc`（v2 用 SHA-1 派生，v3 用 Argon2id） | 本库 |
| PKCS#8 | `BEGIN PRIVATE KEY` / `BEGIN ENCRYPTED PRIVATE KEY` | 不加密；或 PKCS#8 自带的口令加密 | 解密用 BouncyCastle；RSA / ECDSA 导入用 BCL，Ed25519（RFC 8410）由本库取出种子 |
| PKCS#1 RSA / SEC1 EC，不加密 | `BEGIN RSA PRIVATE KEY` / `BEGIN EC PRIVATE KEY` | 无 | BCL |
| 传统加密 PEM | 上一行的文件头 + `Proc-Type: 4,ENCRYPTED` | 口令经一次 MD5 派生 + 3DES / AES-CBC | **拒绝**（见下） |

〔决策〕**只支持上表里的现代格式，传统加密 PEM 有意不实现。**
它是 OpenSSH 7.8 之前 `ssh-keygen` 加口令时的默认格式（今天 `ssh-keygen -m PEM` 仍会写出它）：
口令只经一次 MD5 就成了密钥，没有迭代、没有可调的代价，常配 3DES。为读这种弱格式在安全库里带上它不划算；
而转换只要一条命令。遇到时抛 `SshPrivateKeyException`，**在要口令之前**就说清楚是格式不受支持，
并给出转换办法：`ssh-keygen -p -f <私钥文件>` 改一次口令（新旧口令可以相同），它会把文件重写成 `openssh-key-v1`。

〔决策〕**这个异常的 `NeedsPassphrase` 为 `false`。** `NeedsPassphrase = true` 的含义是
「缺口令或口令不对，再问一次有用」，界面靠它决定要不要再弹输入框；格式不受支持时问多少次都没用。
曾经这种文件被交给 BCL，BCL 不认，结论却报成「口令多半不对」且 `NeedsPassphrase = true` ——
用户一遍遍重输正确的口令，界面一遍遍再弹输入框。

〔决策〕**`.ppk` 的两条完整性检查**：
① v2 / v3 的 `Private-MAC` 是必填的，缺了报 `KeyFormatInvalid` —— 曾经缺了就跳过整段校验，删掉这一行就能改公钥段
（RSA 的 n、e，ECDSA 的曲线与点都取自那里）而不被发现，口令错了也查不出来；
② 私钥半派生出的公钥必须与 `Public-Lines` 是同一把，不是就报 `KeyFormatInvalid` —— 未加密 `.ppk` 的 MAC 键是公开的，
改了公钥段再重算 MAC，MAC 照样对得上；不核对的话拿到的是「不是你以为的那把」钥，症状只是服务端一句「不接受这把公钥」。

〔决策〕**`.ppk` 的结构在派生口令之前就核完**：`Private-MAC` 在、长度对（v2 是 HMAC-SHA-1 的 20 字节，v3 是 HMAC-SHA-256 的 32 字节），
`Public-Lines` / `Private-Lines` 说的行数文件里都有，加密的私钥区是 16 的倍数 —— 哪一样不满足都当场报 `KeyFormatInvalid`，不先跑一遍 Argon2。
这几样残缺说明文件不完整（最常见的是复制粘贴丢了尾行），与口令无关。〔历史〕曾经派生完、在 MAC 上才发现：截断的加密 `.ppk` 要先付一次
Argon2（v3 的参数可以很重，CI 上把一条逐个截断的用例拖过了 30 秒），报出来的还是「口令多半不对」，让人一遍遍重输正确的口令。

〔决策〕**`.ppk` 里的 Ed25519 私钥是定长 32 字节的种子（RFC 8032 的私钥，原样的字节），不是 mpint**：首字节 ≥ 0x80 时也不补前导零。
依据是真 `puttygen`（0.83）的产物 —— 80 把里每一把都是 32 字节，其中 47 把首字节 ≥ 0x80；样本与 `ssh-keygen -y` 导出的公钥一起存在测试里。
照 mpint 规矩写的（带一个前导零、或去掉前导零而短于 32 字节）也照收，归一到 32 字节；读错了的话上面第 ② 条会当场拦住。
〔历史〕早期按 mpint 读：首字节 ≥ 0x80 的文件（约一半）被判「mpint 为负」、根本读不进来。那时的用例全是按同一个理解现拼的 `.ppk`，一起错也测不出来。

〔决策〕**`openssh-key-v1` 同样核对内部一致性**，对不上一律 `KeyFormatInvalid`：
① 文件头部明文的公钥段必须与私钥导出的是同一把（曾经直接丢掉不看 —— 而 `ssh-keygen -y`、agent 列出来的都是公钥段那一把）；
② Ed25519 私钥区里公钥出现两次（单独一份、种子后面一份），种子还能导出第三份，三份必须相同；
③ ECDSA 的密钥类型与曲线名要对得上（`ecdsa-sha2-nistp256` 配 `nistp256`）；
④ RSA 的 `n` 必须正好是 `p·q`（p、q 都大于 1）。坏文件的症状本来只是一句「服务端不接受这把公钥」。

〔决策〕**不用口令读公钥：`SshPrivateKeyFile.TryReadPublicKey(pem, out key)`。** `openssh-key-v1` 的公钥段与 `.ppk` 的
`Public-Lines` 本来就是明文，私钥加了密也读得出；未加密的 PKCS#1 / SEC1 / PKCS#8 由私钥导出。加密的 PKCS#8 与传统加密 PEM
不带明文公钥，返回 `false`；认不出的格式、内容不完整的文件同样只返回 `false`，不抛。明文的那一份**没有**与私钥核对过（核对要先解密），
只拿来显示指纹、写 `.pub`；认证用的是 `Parse` / `LoadAsync` 解出的那一把，上面几条核对都在那里。
用处是导入只有私钥、没有 `.pub` 的文件 —— PuTTY 用户手里通常只有一个 `.ppk`。

〔决策〕**加密 PKCS#8 的 KDF 迭代数上限一千万次**（PBES2 的 PBKDF2，以及 PBES1 / PKCS#12 PBE），交给 BCL 之前先从 DER 里读出来核对，
超了报 `KeyFormatInvalid`。迭代数来自文件，而 **.NET 导入加密 PKCS#8 不设上限**（实测 300 万次照常导入）：被改成 `int.MaxValue` 的文件
按每秒约七百万次要跑五分钟，同步、停不下来。常见取值是 OpenSSL 的 2048、OWASP 建议的 60 万。
〔决策〕**加密 PKCS#8 只解密一次**（BouncyCastle 解出里面的明文 PrivateKeyInfo）：填充校验失败就是口令不对（`KeyPassphraseIncorrect`）；
解开之后**按 PrivateKeyInfo 里的算法标识分派** —— RSA 与 NIST 曲线上的 ECDSA 交给 BCL 导入，Ed25519 见下一条，Ed448 / DSA / 别的曲线报 `Unsupported`
（`NeedsPassphrase = false`，说出是什么钥）。明文 PKCS#8 同样按算法分派。
〔决策〕**PKCS#8 里的 Ed25519 按 RFC 8410 §7 读**（BCL 导入不了这种钥）：`privateKey` 里再包一层 `CurvePrivateKey`（OCTET STRING），
里面是 32 字节种子；按 BER 读（RFC 5958 要求，RFC 8410 附录 A 有一个不定长编码的例子），属性 `[0]` 与以后扩展的字段跳过。
v2 带着公钥 `[1]` 时**核对它是不是种子导出的那一把**，对不上报 `KeyFormatInvalid`（与上面 `openssh-key-v1`、`.ppk` 同一口径）——
RFC 8410 附录 A 的两个错例（公钥少一个字节）真 `ssh-keygen` 照样读得出，交出来的是文件里写的那个公钥。种子不是 32 字节同样是 `KeyFormatInvalid`。
〔历史〕曾经一律报 `Unsupported`，加密的在更早时还被报成「口令不对」（见下）。
〔历史〕早期加密 PKCS#8 看不出钥的类型，逐个按 RSA、ECDSA 交给 BCL 去试、每试一次 KDF 都整个跑一遍，都失败就报「口令多半不对」——
装的是 Ed25519 / DSA 时口令明明是对的，界面一遍遍弹口令框。BouncyCastle 不认的加密方案仍走那条老路：
密文不超过 320 字节的先按 ECDSA 试（椭圆曲线钥连 P-521 带公钥也不到 260 字节，最小的 512 位 RSA 钥也有三百四十多字节）。

〔决策〕**私钥文件是外来输入，读不懂一律是 `SshPrivateKeyException`（`KeyFormatInvalid`）**，不论哪种格式、错在哪一层：
截断（复制粘贴丢了尾行，base64 恰好在 4 字符边界断开）、字段畸形（`.ppk` 的 `Public-Lines: abc`、RSA 的 p 或 q 为 1）。
原来的异常挂在内层。同理，**agent 回的应答格式不对**（身份列表、签名被截断）是 `SshAgentException`（`ProtocolError`，种类 `MalformedReply`）。
曾经让解析层 internal 的异常或 BCL 的 `FormatException` / `DivideByZeroException` 原样漏出去 —— 调用方只接这两种异常，那就一路漏到了界面上。

〔决策〕**写私钥文件：`SshPrivateKeyFile.Format(key, passphrase, comment, kdfRounds)`，只写 `openssh-key-v1` 一种**
（今天 `ssh-keygen` 的默认，拷到别处照样能用）。有口令时 `bcrypt` KDF（16 字节随机盐，默认 16 轮，与 `ssh-keygen` 一致）+ `aes256-ctr`；
没有口令时 cipher 与 KDF 都是 `none`。私钥区以两个相同的随机校验字开头，字段顺序与读取一侧同一份（Ed25519 是公钥 ‖ (种子 ‖ 公钥)；
RSA 是 n、e、d、iqmp、p、q；ECDSA 是曲线名、公钥点、d），然后是注释，末尾按分组（加密时 16、否则 8）填充 1、2、3……；
正文按 70 列折行、`\n` 换行。明文私钥区、派生出的密钥材料、导出的 RSA / ECDSA 私钥参数都用完清零。文件权限（Unix 上 0600）是调用方的事。
新钥由 `InMemorySshSigner.GenerateEd25519()` / `GenerateEcdsa(256 | 384 | 521)` / `GenerateRsa(bits)`（2048–16384、8 的倍数，默认 3072）生成。
对不对只认真工具：用例拿真 `ssh-keygen -y` 读本库写的文件（带口令与不带），导出的公钥要与本库的逐字节一致 ——
填充起点写错时本库自己读自己照样读得回来。
〔历史〕曾经库只能读、不能写，宿主手写了一份只能写**未加密**私钥的容器，中间导出的私钥参数也不清零。

### 4.7 FIDO / U2F 安全密钥（经 agent）

> 依据：OpenSSH `PROTOCOL.u2f`。

`ssh-keygen -t ed25519-sk` / `ecdsa-sk` 在 YubiKey 之类的硬件上生成的钥：私钥永远不离开硬件，每次签名要按一下键 —— 电脑中毒也偷不走钥。

| 类型 | 公钥 blob |
| --- | --- |
| `sk-ssh-ed25519@openssh.com` | `string` 类型 ‖ `string` 公钥（32 字节）‖ `string` application |
| `sk-ecdsa-sha2-nistp256@openssh.com` | `string` 类型 ‖ `string` 曲线名（`nistp256`）‖ `string` 公钥点（65 字节未压缩点，须在曲线上）‖ `string` application |

`SshPublicKey` 认得这两种（`IsSecurityKey`、`SecurityKeyApplication`，签名算法名就是类型名），于是 **agent 里的安全密钥列得出来、
能当凭据出示**：签名请求交给 agent（标志位为空），agent 找硬件签、要用户按键；签回来的名原样交给服务端。转发出去照常。

〔决策〕**第一阶段只经 agent**：直连硬件（Windows `webauthn.dll`、libfido2）的 PIN 与触摸交互是另一回事，不在这一步。

〔决策〕**本库不验安全密钥的签名**（`VerifySignature` 对它们恒为假）：客户端用不上 —— 签名由服务端验；手头也没有能对照的硬件实现，
写了只能自己证明自己。安全密钥做主机密钥、安全密钥的证书（`sk-*-cert-v01@openssh.com`）都不认。

〔已核对〕本库造的两种公钥，真 `ssh-keygen -lf` 读得出、认成 `ED25519-SK` / `ECDSA-SK`、指纹一致。

### 4.8 系统密钥库里的钥（Windows CNG）

企业发的智能卡、合规要求「私钥不落盘」的环境里，钥放在密钥库里、导不出来。`CngSshSigner.Open(名字, 密钥库, 选项)` 打开 Windows CNG 密钥库里
一把有名字的钥做签名器：**私钥不导出，签名交给密钥库做**。

| 密钥库 | `CngProvider` |
| --- | --- |
| 软件密钥库（默认） | `MicrosoftSoftwareKeyStorageProvider` |
| TPM | `MicrosoftPlatformCryptoProvider` |
| 智能卡 | `MicrosoftSmartCardKeyStorageProvider`（或卡厂商的 KSP） |

支持 RSA（`rsa-sha2-512` / `-256`）与 ECDSA P-256 / P-384 / P-521；CNG 没有 Ed25519。

〔决策〕**`IsLocalAndCheap` 为假**：TPM 签一次要上百毫秒，智能卡可能还要输 PIN、弹确认 —— 认证器因此先问服务端认不认这把钥（§4.1 阶段一）再签；
签名放到线程池上做，不堵调用方的线程。私钥导不出来，这把钥也就加不进 agent。

〔决策〕**打不开就当场报**：找不到、没有权限是 `KeyFileUnreadable`；不能签名的钥（ECDH）、不认识的算法是 `Unsupported`。

PKCS#11 令牌与 macOS Secure Enclave 不在这一步（`ISshSigner` 扩展点照样留着，使用者可以自己实现）。

〔已核对〕在当前用户的软件密钥库里现建**不可导出**的 RSA 与 ECDSA 钥，签出来的名公钥验得过；对真 sshd：公钥临时加进 `authorized_keys`，只用这把钥登录。

---

## 五 `password`（RFC 4252 §8）

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1–4 | | 通用，方法名 `"password"` |
| 5 | `boolean` | `FALSE`（改密码时为 `TRUE`） |
| 6 | `string` | 密码（**UTF-8**） |

### 5.1 密码修改请求

服务端可以回 `SSH_MSG_USERAUTH_PASSWD_CHANGEREQ`（**60**，方法专用编号）：

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `byte` | 60 |
| 2 | `string` | 提示文本（UTF-8） |
| 3 | `string` | 语言标记（忽略） |

〔决策〕**配了取新密码的回调就改，没配就把原因说清楚。** `PasswordCredential.NewPasswordProvider`
（`Func<SshPasswordChangeRequest, CancellationToken, ValueTask<string?>>`，默认 `null`）收到这个报文时被调用，
`SshPasswordChangeRequest` 带着服务端的提示（原样，摆上界面前由使用者清洗）与这是第几次要新密码（`Attempt`，从 1 起）。
回调给出新密码后，库发改密码请求：

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1–4 | | 通用，方法名 `"password"` |
| 5 | `boolean` | `TRUE` |
| 6 | `string` | 旧密码（这条凭据的密码） |
| 7 | `string` | 新密码 |

服务端的应答（RFC 4252 §8）：放行 = 改成了，并且登录成功；`FAILURE` 带 partial = 改成了，还要后续认证；
`FAILURE` 不带 partial = **没改成**（不支持改密码，或旧密码不对）；再回 `PASSWD_CHANGEREQ` = 新密码不被接受（太简单之类），
再问一次回调，`Attempt` 递增，**最多 `PasswordCredential.MaxNewPasswordAttempts`（3）次**。
没配回调、回调返回 `null`（这次不改）、没改成、问够了次数，都记为这条口令凭据的一次失败，`Detail` 写明是哪一种
（`Details` 里依次对应 `PasswordChangeNotConfigured`、`NewPasswordNotProvided`、`PasswordChangeFailed`、`NewPasswordRejected`，改成了是 `PasswordChanged`）；
方法用尽时报 `PasswordExpired`（而不是笼统的「方法用尽」）。回调抛 `OperationCanceledException` 与键盘交互的回调同一个口径（`Aborted`）。

〔决策〕**协议里没有「再输一次」这一步**：输错了的新密码会直接成为账户的密码。所以让用户输两遍、自己比对是界面的事，
库只发它拿到的那一个。改成之后，使用者保存着的旧密码就过时了，更不更新由使用者决定。

理由：密码过期在企业环境里很常见，而「客户端直接断开且不说为什么」是用户最难自救的一种失败；
能当场改掉，就不必再去找管理员或换别的客户端。
〔历史〕早期只认得这个报文、不实现改密码流程，请求里的「改密码」标志永远发 `FALSE`。
OpenSSH 的 `sshd` 不发这个报文（过期密码走 PAM 的键盘交互），用例由测试服务端按 RFC 4252 §8 的四种应答来演。

### 5.2 安全要求

- 密码**必须**以 UTF-8 编码，且**禁止**做任何规范化（NFC/NFKC）——
  服务端拿到的是什么就比什么。
- 密码在内存里的生命周期要尽量短，用完 `ZeroMemory`。
  〔决策〕凭据接口收 `Func<CancellationToken, ValueTask<...>>` 而不是 `string`，
  让使用者可以在真正需要时才解密取出。
- 〔决策〕**私钥的口令同理**：`SshPrivateKeyFile.Parse` / `LoadAsync` 除了收 `string` 的重载，还有收 `ReadOnlySpan<char>` /
  `ReadOnlyMemory<char>` 的 —— 口令放在调用方自己的 `char[]` 里，用完自己清零（`string` 不可变，清不掉）。
  库里由口令派生出的中间副本（UTF-8 字节、派生出的密钥与 IV、解出的明文私钥区）一律清零。
  **取消令牌交给口令派生**：`bcrypt_pbkdf` 逐轮检查，Argon2 与 PBKDF2 开算之前检查；取消时抛 `OperationCanceledException`，
  不被包成「私钥格式不对」。〔历史〕早期 `LoadAsync` 的令牌只管读文件，高轮数的私钥一旦开算就停不下来。
  〔未实现〕私钥文本本身仍以 `string` 进来（各格式的解析基于 `string`）—— 未加密私钥文件的内容清不掉，这是现在的边界。
- **禁止**把密码写进任何日志或 `IPacketTap`（总则 §5.5）。

---

## 六 `keyboard-interactive`（RFC 4256）—— 2FA / OTP 的落点

> **这是自己实现 SSH 库的头号动因之一。** 堡垒机上的 Google Authenticator、Duo、
> RSA SecurID 走的都是这条路。

### 6.1 请求

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1–4 | | 通用，方法名 `"keyboard-interactive"` |
| 5 | `string` | 语言标记，〔决策〕发空串 |
| 6 | `string` | 子方法提示，〔决策〕发空串（让服务端自己挑） |

### 6.2 `SSH_MSG_USERAUTH_INFO_REQUEST`（60，方法专用）

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `byte` | 60 |
| 2 | `string` | `name` —— 对话框标题（UTF-8，可空） |
| 3 | `string` | `instruction` —— 说明文字（UTF-8，可空） |
| 4 | `string` | 语言标记（忽略） |
| 5 | `uint32` | `num-prompts` |
| 6 | 重复 `num-prompts` 次 | `string prompt`（UTF-8） ‖ `boolean echo` |

### 6.3 `SSH_MSG_USERAUTH_INFO_RESPONSE`（61，方法专用）

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `byte` | 61 |
| 2 | `uint32` | `num-responses` —— **必须**等于请求里的 `num-prompts` |
| 3 | 重复 | `string response`（UTF-8） |

### 6.4 时序 —— 可以来回多轮

```mermaid
sequenceDiagram
    participant C as 客户端
    participant H as 使用者的回调
    participant S as 服务端

    C->>S: USERAUTH_REQUEST · keyboard-interactive
    loop 服务端想问几轮就几轮
        S->>C: INFO_REQUEST（name / instruction / prompts[]）
        alt num-prompts == 0
            Note over C: 纯展示，**不调用回调**，直接回空响应
            C->>S: INFO_RESPONSE（0 条）
        else
            C->>H: PromptAsync(challenge)
            H-->>C: responses[]
            C->>S: INFO_RESPONSE（逐条）
        end
    end
    S->>C: SUCCESS / FAILURE(partial_success?)
```

**六条必须**：

1. **`num-prompts == 0` 是合法的**，用于纯展示信息（「请按下硬件令牌上的按钮」）。
   此时**不应**弹窗要用户输入，直接回一个 0 条响应的 `INFO_RESPONSE`。
   〔决策〕但**要把 `instruction` 交给回调**（用一个 `IsInformationalOnly = true` 的
   challenge），让 UI 能显示「请按令牌」这句话 —— 否则用户对着一个没反应的界面干等。
2. **响应条数必须与提示条数完全相等**，多一条少一条都是协议错误。
3. **`echo == false` 的提示必须以密码方式采集**（不回显）。
   `echo == true` 的通常是用户名或一次性附加信息。
4. **轮数必须有上限**（〔决策〕**64 轮**）。服务端理论上可以无限问下去，
   那是一个拿用户注意力做的拒绝服务。
5. **单轮提示数上限**（〔决策〕**32 条**）、**各字符串长度上限**（〔决策〕**4 KiB**）。
6. `name` / `instruction` / `prompt` 都来自**未认证的对端**，
   是注入面。库原样交给使用者，但**文档里必须写明**：
   展示这些文本时要按不可信内容处理（不解释控制字符、不当作富文本）。

### 6.5 与密码的关系

很多服务器同时开放 `password` 与 `keyboard-interactive`，
且后者的唯一提示就是「Password:」。

〔决策〕**提供 `PasswordCredential.CanAnswerKeyboardInteractive`（默认 `true`）**：
当 `keyboard-interactive` 的提示只有一条、且 `echo == false` 时，
自动用密码作答，不打扰使用者。

理由：这是 OpenSSH 客户端的实际行为，用户期望的也是这个。
但**必须**能关掉 —— 在真正的 2FA 场景里，第一条提示可能就是动态码，
自动填密码只会白白消耗一次尝试。

〔决策〕**同一次键盘交互里密码至多作答一次**；之后的轮次（哪怕形状同样是单条不回显）回空串，让服务端干脆地拒绝，再换下一条凭据。
理由：PAM 两步验证常见的流程是「Password:」一轮、「Verification code:」再一轮，两轮都是单条不回显。
只看形状不看轮次的话，第二轮也把密码发出去 —— 白耗一次失败计数，而且 pam_radius、Duo 一类模块
会把这一轮的应答转发到 RADIUS 或第三方服务，密码就这样离开了目标主机。

---

## 七 扩展协商（RFC 8308）

### 7.1 `SSH_MSG_EXT_INFO`（7）

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `byte` | 7 |
| 2 | `uint32` | `nr-extensions` |
| 3 | 重复 | `string name` ‖ `string value` |

**可能出现在两个位置**（RFC 8308 §2.3）：

1. 首次 `NEWKEYS` **之后**立刻；
2. `SSH_MSG_USERAUTH_SUCCESS` **之前**。

两个位置都要能收。**其它位置收到 → 协议错误。**

### 7.2 我们关心的扩展

| 扩展 | 用途 |
| --- | --- |
| `server-sig-algs` | §4.4 —— 没有它就无法安全选择 RSA 签名算法 |
| `delay-compression` | 〔决策〕**不实现**。`zlib@openssh.com` 有自己的延迟启用规则，在 `SSH_MSG_USERAUTH_SUCCESS` 之后，分别对谈成该算法的方向生效（00 §6.5）。 |
| `no-flow-control` | 〔决策〕**不实现**。我们的窗口管理依赖流控 |
| `elevation` | 〔决策〕**不实现**（Windows 服务端专用） |
| `publickey-hostbound@openssh.com` | 〔决策〕**不做**。它为的是 agent 的目的地约束能在**转发出去的**那几跳上核对；第一跳的目的地由会话声明交给 agent（`07-forwarding.md` §7.4），而本库永远是第一跳 —— 经跳板时每一跳也都是本机直接认证 |

**未知扩展一律忽略**，不报错。

---

## 八 横幅（`SSH_MSG_USERAUTH_BANNER`，53）

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `byte` | 53 |
| 2 | `string` | 文本（UTF-8） |
| 3 | `string` | 语言标记（忽略） |

- **可以在认证期间的任何时刻到达，可以多次。**
- 交给 `SshConnectionOptions.BannerHandler`。
- 〔决策〕限制：单条 ≤ 64 KiB，累计 ≤ 256 KiB，条数 ≤ 1024。超限断开。
- 同 §6.4 第 6 条：这是不可信文本，文档必须写明。

---

## 九 边界与错误速查

| 情况 | 失败原因 | 说明 |
| --- | --- | --- |
| `SERVICE_REQUEST` 被拒 | `ProtocolError` | 服务端不提供 `ssh-userauth`，极罕见 |
| 全部方法试完仍未成功 | `AuthenticationMethodExhausted` | **带逐条尝试记录**（§3.4） |
| 服务端撞满自己的 `MaxAuthTries` 后断开 | `Disconnected` | §2.2 第 3 条。公钥不受本库的失败上限约束，总次数由它兜底 |
| 私钥是传统加密 PEM（`Proc-Type: 4,ENCRYPTED`） | `Unsupported` | §4.6。`SshPrivateKeyException.NeedsPassphrase = false` —— 不要再弹口令框 |
| 服务端只给 `keyboard-interactive` 且我们没配对应凭据 | `TwoFactorRequired` | 〔决策〕单独一个原因码 —— 让 UI 能说「这台机器需要动态码」 |
| `INFO_RESPONSE` 条数不符 | `ProtocolError` | |
| 交互轮数 / 提示数 / 长度超限 | `ProtocolError` | §6.4 |
| 横幅超限 | `ProtocolError` | §8 |
| `EXT_INFO` 出现在非法位置 | `ProtocolError` | §7.1 |
| 认证期间收到通道消息（80–127） | `ProtocolError` | 认证完成前连接协议尚未启动 |
| 认证超时 | `Timeout` | 〔决策〕独立于 `ConnectTimeout`：`AuthenticationTimeout` 默认 2 分钟 —— 用户要去掏手机看动态码 |
| `gssapi-with-mic`：`GSSAPI_RESPONSE` 的 OID 与我们发的不符 | `ProtocolError` | §10.5 第 1 条 |
| `gssapi-with-mic`：令牌轮数 / 长度 / `GSSAPI_ERROR` 条数超限 | `ProtocolError` | §10.8 |
| `gssapi-with-mic`：交换期间收到不该出现的号（63 / 64 / 66 或本节没列的 60–79） | `ProtocolError` | §10.5 第 8 条 |

〔决策〕**认证超时独立计时**，与主机密钥裁决（§03 5.3）同一个理由：
任何需要人参与的步骤都不该被一个为网络往返设计的超时打断。

---

## 十 `gssapi-with-mic`（RFC 4462 §3）—— Kerberos 单点登录

> 用当前操作系统用户已经拿到的 Kerberos 票据登录（Windows 域登录、Linux / macOS 上 `kinit` 之后的票据缓存），
> 不输密码、不碰私钥。企业内网与 AD 环境的常见要求。

### 10.1 范围

| 做 | 不做 |
| --- | --- |
| `gssapi-with-mic` 方法（RFC 4462 §3） | `gssapi-keyex` 与 `gssapi-*` 系列密钥交换（RFC 4462 §2）—— 主机身份已由主机密钥 / 主机证书承担 |
| 只提供 **Kerberos V5** 一种机制，OID `1.2.840.113554.1.2.2` | SPNEGO 机制（`1.3.6.1.5.5.2`）、NTLM —— 服务端（OpenSSH）只认裸 Kerberos 机制 |
| 用**已有**的票据（操作系统的凭据缓存） | 自己去 KDC 取票（相当于替用户 `kinit`、要用户的密码）—— 拿票是操作系统与用户的事 |
| 可选的凭据委派（把可转发的票据交给服务端） | 早期草案里不带 MIC 的 `gssapi` 方法 —— 认证结果不与本次会话绑定 |

〔决策〕**GSS-API 走 BCL 的 `NegotiateAuthentication`**（Windows 上是 SSPI，Linux / macOS 上是系统的 GSSAPI 库），
包名选 `Kerberos`。不引入新依赖，不 P/Invoke GSSAPI —— 平台差异由 BCL 吸收（3.3 依赖纪律）。
认证器经一层内部的「安全上下文」接口调用它，单元测试换成假的上下文，不需要 KDC。

### 10.2 凭据

`GssApiCredential`（`SshCredential` 的第四种，§2.2 的〔决策〕随之更新）：

| 属性 | 含义 | 默认 |
| --- | --- | --- |
| 目标主机名 | 拼服务主体 `host@<名字>` 用的名字 | 空 = 用这一跳拨号时的主机名（§10.6） |
| 允许委派（`AllowDelegation`） | 是否把可转发的票据交给服务端（服务端上再 `ssh` / 访问共享时免密） | **关** |
| 能否无交互认证 | 恒为是 —— 只用缓存里的票据，从不弹框 | 是 |

方法名 `"gssapi-with-mic"`；尝试记录（§3.4）里的标签写 `Kerberos`。

〔决策〕**委派默认关**。委派等于把一张能代表用户去访问其它服务的票据交给目标主机，
目标主机上的 root 可以拿它冒充用户。只有使用者显式打开时才请求委派。

### 10.3 请求

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1–4 | | 通用（§2.3），方法名 `"gssapi-with-mic"` |
| 5 | `uint32` | 机制个数 —— 〔决策〕恒为 1 |
| 6 | `string` | 机制 OID 的 **DER 编码**（含标签 `0x06` 与长度字节）。Kerberos V5 是 11 字节：`06 09 2A 86 48 86 F7 12 01 02 02` |

〔决策〕**先在本地生成第一个令牌，再发请求。** 建立安全上下文的第一步不需要服务端的任何输入；
如果这一步就失败（没有票据、KDC 不可达、服务主体不存在），这条凭据记成 `SkippedNoMaterial`（§3.4），
**不发请求** —— 不白耗服务端的 `MaxAuthTries`，尝试记录里写明本地失败的原因。

### 10.4 方法专用消息（60–79 号段）

| 号 | 名称 | 方向 | 字段 |
| :-: | --- | --- | --- |
| 60 | `SSH_MSG_USERAUTH_GSSAPI_RESPONSE` | 服务端 → 客户端 | `string` 服务端选中的机制 OID（DER） |
| 61 | `SSH_MSG_USERAUTH_GSSAPI_TOKEN` | 双向 | `string` 令牌 |
| 63 | `SSH_MSG_USERAUTH_GSSAPI_EXCHANGE_COMPLETE` | 客户端 → 服务端 | （无） |
| 64 | `SSH_MSG_USERAUTH_GSSAPI_ERRTOK` | 客户端 → 服务端 | `string` 错误令牌 |
| 65 | `SSH_MSG_USERAUTH_GSSAPI_ERROR` | 服务端 → 客户端 | `uint32` 主状态 ‖ `uint32` 次状态 ‖ `string` 消息（UTF-8）‖ `string` 语言标记 |
| 66 | `SSH_MSG_USERAUTH_GSSAPI_MIC` | 客户端 → 服务端 | `string` MIC |

〔注意〕60 与 61 和 `publickey` 的 `PK_OK`（60）、`keyboard-interactive` 的 `INFO_REQUEST` / `INFO_RESPONSE`（60 / 61）同号。
方法专用号段的含义**只由当前正在进行的方法决定**，解码时不能脱离方法上下文。

### 10.5 时序

```mermaid
sequenceDiagram
    participant C as 客户端
    participant G as 安全上下文（SSPI / GSSAPI）
    participant S as 服务端

    C->>G: 初始化（目标 host@名字，要求双向认证 + 完整性，可选委派）
    G-->>C: 第一个令牌（失败 → SkippedNoMaterial，不发请求）
    C->>S: USERAUTH_REQUEST · gssapi-with-mic · 1 个机制（Kerberos）
    alt 服务端不接受这个机制
        S->>C: USERAUTH_FAILURE
    else
        S->>C: GSSAPI_RESPONSE（选中的机制）
        C->>S: GSSAPI_TOKEN（第一个令牌）
        loop 直到本地上下文建立
            S->>C: GSSAPI_TOKEN
            C->>G: 喂入
            G-->>C: 下一个令牌（可能没有）
            opt 有令牌
                C->>S: GSSAPI_TOKEN
            end
        end
        Note over S: 任何时候都可能夹着 GSSAPI_ERROR（65）
        C->>G: 对 MIC 输入求完整性校验值
        C->>S: GSSAPI_MIC
        S->>C: SUCCESS / FAILURE(partial_success?)
    end
```

**逐条规则**：

1. **`GSSAPI_RESPONSE` 里的 OID 必须与我们发出的逐字节相同**，否则是协议错误 —— 我们只提供了一种机制，服务端选不出别的。
2. 收到 `GSSAPI_RESPONSE` 之后**立即**发第一个令牌（它在发请求之前就已经生成好了，§10.3）。
3. 之后每收到一个 `GSSAPI_TOKEN` 就喂给安全上下文：产出令牌就回一个 `GSSAPI_TOKEN`；上下文报「已建立」就进入第 5 条。
   上下文已经建立之后服务端还发 `GSSAPI_TOKEN` → 协议错误。
4. **`GSSAPI_ERROR`（65）可以在交换期间任何时刻到达，可以多次。** 它只是附加诊断，不改变流程：
   消息文本先过 `PeerText.Sanitize`，记进这次尝试的 `Detail`，然后继续等下一条消息。
5. **上下文建立之后必须满足两件事，否则本地放弃这次尝试（记 `Failure`）**：
   - 双向认证已完成（服务端也证明了自己是 `host@名字`）—— 不完成就等于没验证服务端的 Kerberos 身份；
   - 完整性保护可用 —— 下一步的 MIC 离不开它。
6. 发 `GSSAPI_MIC`（66），MIC 的输入见 §10.7。然后按通用规则读结果：`SUCCESS`、`FAILURE`（含部分成功，§3.3）。
7. 交换期间收到 `USERAUTH_FAILURE`（51）：这次尝试失败，刷新可用方法列表，按 §2.2 继续。
8. 交换期间收到 60–79 里本节没列的号、或 63 / 64 / 66 这几个只该由客户端发的号 → 协议错误。

〔决策〕**从不发 `GSSAPI_EXCHANGE_COMPLETE`（63）。** 它是「没有完整性保护时」的收尾方式，服务端凭它认定认证成功，
但认证结果**没有与本次会话的 `session_id` 绑定** —— 中间人可以把别处的 Kerberos 交换接到这条连接上。
Kerberos 机制总能提供完整性保护；真提供不了时按第 5 条本地放弃。

〔决策〕**不发 `GSSAPI_ERRTOK`（64）。** BCL 的安全上下文在失败时不交出错误令牌。本地失败时直接放弃这次尝试：
下一条凭据的 `USERAUTH_REQUEST` 按 RFC 4252 §5 让服务端放弃上一轮（「客户端可以随时发新的认证请求，服务端必须放弃之前的尝试」）；
没有下一条凭据时认证以 `AuthenticationMethodExhausted` 结束，连接随之关闭。

〔注意〕这是 §3.4「`SkippedNoMaterial` 只记凭据自己的问题、而且只在没有请求在途时」那条规则之外的**唯一一处中途放弃**，所以记 `Failure` 而不是跳过。
它不会让应答错位：本地失败只发生在**喂入服务端令牌之后、我们该回话的时刻** —— 服务端此刻在等我们的令牌或 MIC，没有它要发的应答；
下一条请求发出之后读到的第一条结果就是那条请求的。

### 10.6 服务主体名

- 形式是基于主机的服务名 `host@<名字>`（GSS-API 的 hostbased service 名字类型）；SSPI 下等价的写法是 `host/<名字>`。
- 〔决策〕`<名字>` 用凭据里给的目标主机名；没给时用**这一跳拨号时的主机名原样**（使用者在连接里填的那个），
  **不做反向 DNS 规范化**。反解出来的名字取决于 DNS 的 PTR 记录，攻击者控制了 DNS 就能让客户端去要另一台主机的票据；
  需要别名映射的环境由使用者在凭据里显式填目标主机名。
- 主机名是 IP 字面量时照样拼 —— 多半没有对应的服务主体，第一个令牌就会失败，按 §10.3 记 `SkippedNoMaterial`，原因如实写。
- 经跳板时每一跳各用自己的主机名（[09 §5](09-dialing.md)：每一跳都是本机直接认证）。

### 10.7 MIC 的输入 —— 必须逐字节精确

对下面这段字节求 GSS-API 完整性校验值（`GSS_GetMIC`，默认保护质量）：

| # | 类型 | 字段 |
| :-: | --- | --- |
| 1 | `string` | `session_id`（03 的交换哈希，首次 KEX 的那一个，重协商后不变） |
| 2 | `byte` | `SSH_MSG_USERAUTH_REQUEST` = 50 |
| 3 | `string` | 用户名（与请求里的逐字节相同） |
| 4 | `string` | 服务名 `"ssh-connection"` |
| 5 | `string` | 方法名 `"gssapi-with-mic"` |

〔注意〕与 `publickey` 的签名输入（§4.3）是同一种做法：前缀是**带长度的** `session_id`，不是裸字节。
这段输入**不发出去**，只用来求 MIC。

### 10.8 上限

| 项 | 〔决策〕上限 | 超限 |
| --- | --- | --- |
| 令牌往返轮数（服务端发来的 `GSSAPI_TOKEN` 条数） | 16 | 协议错误 |
| 单个令牌长度 | 64 KiB | 协议错误 |
| `GSSAPI_ERROR` 条数 | 16 | 协议错误 |
| `GSSAPI_ERROR` 的消息长度 | 4 KiB（超出部分截断后再进 `Detail`） | 截断，不报错 |

Kerberos 的正常交换是一个来回（AP-REQ / AP-REP），16 轮已经很宽；服务端无限回令牌是拿 CPU 做的拒绝服务。

### 10.9 失败归类

新增五种 `SshAuthDetailKind`（§3.4 的表随之补上），界面按种类与参数拼说明：

| 种类 | 参数 | 何时 |
| --- | --- | --- |
| `GssApiUnavailable` | `Error`（本地安全上下文给的原因） | 第一个令牌就生成不了 |
| `GssApiMechanismRefused` | — | 请求之后服务端直接回 `FAILURE` |
| `GssApiExchangeFailed` | `Error` | 交换中途本地安全上下文报错 |
| `GssApiServerError` | `ServerText`（`GSSAPI_ERROR` 的消息原文，截断到 4 KiB） | 每收到一条 `GSSAPI_ERROR` 记一条 |
| `GssApiProtectionUnavailable` | — | 上下文建立了，但双向认证没完成或没有完整性保护 |


| 情况 | 尝试记录 | 说明 |
| --- | --- | --- |
| 本地生成第一个令牌失败（没票据、KDC 不可达、服务主体不存在、平台没有 GSSAPI 库） | `SkippedNoMaterial` | 不发请求（§10.3）；`Detail` 写本地失败的原因 |
| 服务端不提供 `gssapi-with-mic` | `SkippedNotOffered` | 通用规则（§2.2） |
| 请求之后服务端直接回 `FAILURE` | `Failure` | 不接受 Kerberos 机制，或这个用户不允许用它 |
| 交换中途本地安全上下文报错 | `Failure` | `Detail` 写原因，附上服务端发过的 `GSSAPI_ERROR` 文本 |
| 双向认证没完成 / 没有完整性保护 | `Failure` | §10.5 第 5 条 |
| 发了 MIC 后 `FAILURE` | `Failure`（或 `PartialSuccess`） | MIC 被拒，或服务端账号映射（`.k5login`）不允许这个主体 |
| OID 不符、超限、不该出现的消息号 | 连接级 `ProtocolError` | §10.5 第 1、3、8 条，§10.8 |
