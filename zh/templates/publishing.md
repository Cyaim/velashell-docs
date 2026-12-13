# 编译、打包、签名与发布

> 相关文档:[开发指南](dev-guide.md) · [CLI 手册](../cli/cli.md) · [SDK 参考](../sdk/sdk-reference.md)
> 插件商店:<https://market.easilynet.top>

本篇讲插件从"本机能跑"到"别人能装"的全过程。三件事:**出一个正确的包**、
**签一个稳定的名**、**把它交到用户手里**。

---

## 1. 发布前先定的三件事

### 1.1 插件 id 不可变

`plugin.json` 的 `id` 一旦发布就**不要再改**。它同时是:

- 命令 id 的前缀(`acme.snippets.run`);
- 插件私有数据与机密的命名空间(改 id = 用户数据凭空消失);
- 升级识别的依据(同 id 覆盖安装)。

命名约定 `<发布者>.<名称>`,字符集 `[a-z0-9.-]`,首尾必须是字母或数字,≤64 字符。

### 1.2 版本号与三道兼容闸

| 字段 | 谁来判 | 写错的后果 |
| --- | --- | --- |
| `version` | 语义化版本,`1.2.0` / `1.2.0-beta.1` | 商店与升级逻辑按它排序 |
| `apiLevel` | 高于宿主支持的代际 → 拒载 | 只在**破坏性**变更时才动,平时保持 `1` |
| `minHostVersion` | 低于它的宿主 → Incompatible | 只填写插件首次依赖的新宿主 API 所对应的第一个兼容宿主发布;不要填 Avalonia 版本或 `minSdkVersion` |
| `minSdkVersion` | 宿主内置 SDK 低于它 → Incompatible | **用到新 SDK 面的插件必须声明**,见下 |

`apiLevel` 太粗:它只管破坏性变更,而 SDK 的新增接口方法/DTO 字段不算破坏性。
用了 `IRemoteTunnelApi`(SDK 1.2)、`ITerminalViewApi`(1.3)、工作区变体(1.3.1)
却不声明 `minSdkVersion` 的插件,会在老宿主上装上、激活,然后在第一次调用新方法时抛
`MissingMethodException`。声明了,老宿主就在**发现期**干净地标 Incompatible 并说清该升级什么。

> 宿主自身的工具链能力(如 SDK 1.4 的 `HostRegistry`)不需要声明 —— 插件代码不调用它。

`vela-plugin doctor` 会拿本机宿主核对这三道闸。

### 1.3 宿主模式

`hostMode` 决定插件跑在哪:

- `inProcess`(默认):宿主进程内的可收集 ALC。面板可停靠成主窗口标签页,可用
  `Protocols` / `Workspaces` / `RemoteTunnel` / `Network` / `TerminalView` 这几项能力。
- `isolated`:独立 `VelaShell.PluginHost` 进程,崩溃/卡死不影响宿主;面板是独立卡片窗口。

发布后改 `hostMode` 是**行为变更**,请当作次版本升级并在更新说明里写清。

---

## 2. Release 构建

```bash
dotnet build -c Release
```

插件工程只引一个包 `VelaShell.PluginSdk.Build`,它把这些一并带到:

- `EnableDynamicLoading=true` → 生成 `deps.json`(ALC 解析插件自带依赖的依据)、
  依赖复制到输出目录;
- `plugin.json` 复制进输出目录(宿主的插件发现只认它);
- **共享程序集不落地**:`VelaShell.PluginSdk.dll` 与 `Avalonia*.dll` 被排除出输出与 `.vpx` ——
  装载器强制它们回落到宿主那一份(跨 ALC 的类型必须同一),带着只是徒增体积;
- 对插件**直接引用**的 `Avalonia` / `Avalonia.AvaloniaEdit`,核对解析出的实际包版本与
  `VelaAvaloniaVersion` / `VelaAvaloniaEditVersion`;
- 构建后的清单校验(与宿主装载时同一套规则)。

`.Build` 与 SDK 不依赖或传递 Avalonia。使用 AXAML/UI 的插件必须从目标宿主
`VelaShell/src/Directory.Packages.props` 读取准确版本,设置相应属性并显式写
`PackageReference ... ExcludeAssets="runtime"`;直接引用提供 AXAML/compiler 的 build/compile 资产。
不使用这些包时不要声明属性。名字以 `Avalonia` 开头、但宿主未提供的第三方包仍会被装载器按共享程序集
处理,不能靠打包进去绕过。

原生依赖(P/Invoke 的 `.so` / `.dylib` / `.dll`)随 `deps.json` 的 RID 资产解析,
你需要为目标平台各出一份包,或在包里带齐全部 RID 的原生资产。

---

## 3. 打包 `.vpx`

```bash
dotnet build -c Release -t:PackVpx
# → bin/vpx/acme.snippets-0.1.0.vpx

# 或显式打包某个产物目录
vela-plugin pack bin/Release/net11.0 -o dist/
```

`.vpx` 是 VelaShell 的**专属容器**,不是改了后缀的 zip:

```text
┌ 64 字节头部 ─────────────────────────────────────────────┐
│ 魔数 56 50 58 1A · 格式版本 · 标志位 · 载荷长度            │
│ 载荷 SHA-256 · 掩码随机数 · 头部 CRC32                    │
└──────────────────────────────────────────────────────────┘
  掩码变换后的 zip 载荷
  可选:包尾签名块(JSON:alg / publicKey / signature)
```

签名签的是那 64 字节头部,而头部里含载荷长度与摘要 —— 等价于对全包签名。

包内应当有:入口 dll、`deps.json`、插件自带的第三方依赖、`plugin.json`、资源文件。
**不应当有**:`VelaShell.PluginSdk.dll`、`Avalonia*.dll`、`.pdb`(可选,调试符号会让包变大)、
任何密钥或凭据。`vela-plugin doctor` 与 `vela-plugin info` 都能帮你核。

### 3.1 插件图标(可选)

在包根目录放一张 `icon.png`,宿主的「插件管理」窗口与插件商店的列表、详情页就显示它;不放则显示显示名的首字母。
清单里不需要加字段。

- **文件名**:`icon.png`,全小写,放在包根目录(区分大小写,`Icon.png` 不认)。
- **格式**:PNG,**正方形**,边长 64–1024 像素,文件不超过 **256 KB**(宿主与商店取较严的一边)。
- **让它进包**:把文件放在项目根目录,在 `.csproj` 里加一条,构建时复制到输出根目录:

  ```xml
  <ItemGroup>
    <None Include="icon.png" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
  ```

- **不合格的后果**:不影响打包、上传与发布,只是不显示图标、照旧显示首字母;商店会在检测报告里留一条 `ICON_IGNORED` 提示,上传前的预检也会说。
- **建议自带底色**:宿主与商店不替图标垫底色,透明底的纯白或纯黑图标放在浅色或深色主题上会看不清。
- **图标跟着最新已发布版本走**:新版本没带 `icon.png`,商店就不再显示图标;已上架的旧版本不会补图标,要发新版本才有。

---

## 4. 签名

### 4.1 生成密钥(一次性)

```bash
vela-plugin keygen -o ~/keys/acme.pem
# Private key written to ...  (keep it secret, keep it backed up)
# Public key (base64 SPKI): MFkwEw...
# Fingerprint: 3F2A ...
```

ECDSA P-256 + SHA-256(不用 Ed25519:它不在 BCL 里,而契约程序集不允许引重量级第三方库)。

> **私钥 = 你的发布者身份。** 离线备份,别提交进仓库。丢了就只能换钥,而换钥意味着
> 所有老用户在升级时会被重新问一次"是否信任这个发布者"。

### 4.2 签名与验签

```bash
# 打包时直接签
dotnet build -c Release -t:PackVpx -p:VelaSigningKey=$HOME/keys/acme.pem

# 或给已有的包补签
vela-plugin sign dist/acme.snippets-0.1.0.vpx -k ~/keys/acme.pem
vela-plugin verify dist/acme.snippets-0.1.0.vpx -k "MFkwEw..."   # 期望公钥
```

### 4.3 用户那一侧看到什么

| 包的状态 | 安装体验 |
| --- | --- |
| 签名有效 + 公钥已在本机受信 | 直接安装 |
| 签名有效 + 发布者未受信 | 弹出**公钥指纹**,要求用户经你的官方渠道核对后选择"信任发布者并安装" |
| 未签名 | 黄色警示("插件能以你的账号权限执行代码,仅在信任来源时安装"),需明确确认 |
| 签名损坏 / 内容被改过 | **一律拒装**,没有绕过入口 |

安装成功后宿主会落一份**受保护的安装收据**(内容哈希 + 完整性保护)。此后插件目录里的文件
被改动过,启动时会被标为 Invalid 并提示重装 —— 这是防"装完之后被别的程序掉包"。

所以:**请签名并公开你的公钥指纹**(README、商店页、官网都放一份)。指纹是用户唯一能
核对的东西,而且升级时的连续性也靠它。

---

## 5. 发布到插件商店

VelaShell 的插件商店在 <https://market.easilynet.top>。

上架之后,用户装你的插件有两条路:

```bash
vela-plugin install <你的插件 id>          # 命令行,SDK 1.5.0 起
```

或者从商店页下载 `.vpx`,在 VelaShell 的「插件管理页 → 安装 .vpx…」里选文件。
两条路落到同一个目录,差别只有一处:管理页会额外落一份**受保护的安装收据**做事后防篡改,
命令行造不出那份收据(密钥在宿主进程里),但它在装之前会把整包摘要、容器摘要、签名、
清单一致性与宿主兼容性全部核一遍。细节见 [CLI 手册](../cli/cli.md#2-从插件商店安装)。

> 商店侧的具体提交表单/接口以站点为准,下面列的是**无论走哪种表单都需要准备好的材料**。

### 5.1 提交材料清单

| 材料 | 来源 | 说明 |
| --- | --- | --- |
| `.vpx` 包 | `dotnet build -c Release -t:PackVpx` | **务必是签过名的** Release 包 |
| 插件 id / 版本 / 显示名 | `plugin.json` | 与包内清单完全一致,商店按 id 归档、按版本排序 |
| 发布者与作者 | `plugin.json` 的 `publisher` / `author` | 管理页会显示 `author`,缺省回退 `publisher` |
| 公钥指纹 | `vela-plugin keygen` / `sign` 的输出 | 用户核对身份的唯一凭据;**首次提交后不要更换** |
| 简介与截图 | 自备 | 一句话说清"它解决什么问题",截图至少一张主界面 |
| 兼容性声明 | `apiLevel` / `minHostVersion` / `minSdkVersion` | 商店据此告诉用户"你的 VelaShell 版本能不能装" |
| 更新说明 | 自备 | 每个版本一段;新增权限/新增能力务必写明 |
| 许可与源码地址 | `plugin.json` 的 `license` / `homepage` | 开源插件强烈建议给出仓库地址 |

提交前跑一遍:

```bash
vela-plugin doctor                     # 环境与清单体检
vela-plugin verify dist/xxx.vpx        # 签名自洽
vela-plugin info   dist/xxx.vpx        # 包头、指纹、清单三者对得上
```

### 5.2 发布节奏与更新

- **同 id 覆盖升级**:用户装新版时旧目录被替换,插件数据(KV / 机密 / 时序库)保留。
  数据结构变了要自己做迁移 —— 卸载才会清数据,升级不会。
- **同 id 请始终用同一把私钥**:换钥会让用户在升级时重新面对信任提示。
- **降级**:用户可以装回旧版 `.vpx`;若新版写过不兼容的数据结构,旧版要能容忍(读不懂就重建)。
- **撤回**:发现严重问题时可在商店「我的插件」里撤回该版本,或用 `vela-plugin withdraw <id>@<version> --yes`(需带 `withdraw` 权限的 API 密钥)从商店物理删除该版本并尽快发补丁版。宿主目前**没有**远程吊销机制,
  所以已经装到用户机器上的版本不会自动消失 —— 这是把兼容性与安全性做在发布前的理由。

### 5.3 CI 里出包(GitHub Actions 示例)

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

      # 私钥走加密机密,落盘后立刻用完即弃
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

`vela-plugin doctor` 在 CI 里同样可用(有阻断性问题时退出码 1),但它需要一份宿主才能
核对版本闸;CI 上没有宿主时它只做工程侧检查。

### 5.4 从 CI 直接推进商店(可信发布)

不想每次发版都手动上传,可以让 GitHub Actions 直接把 `.vpx` 推进商店。用的是**可信发布**
(与 PyPI 的 Trusted Publishing 同一机制):CI 里**不存任何商店密钥**,而是向 GitHub 申请一枚
只对这次运行有效、几分钟即过期的 OIDC 令牌,商店核对令牌里的仓库、工作流与环境是不是你登记过的。
包推进去之后照样进隔离区、过签名校验、内容检查与病毒扫描,与手动上传完全一样 —— 可信发布放宽的只是「谁能把包交进来」,不豁免任何检测:包里有 `.exe` 之类商店拒收的文件,经 CI 推也一样被拒。

**一次性准备:**

1. **首个版本手动上传。** 可信发布只给已有插件发新版本,不认领新 id —— 插件 id 归谁,必须是登录的人决定的。
2. 在商店「我的插件」里点该插件的 **可信发布**,登记:
   - **GitHub 仓库**:`owner/repo`。商店会向 GitHub 查出仓库的数字 id 存下,以后按 id 匹配 ——
     仓库改名不受影响,被删后有人同名重建则过不去。私有仓库需要商店配置了 GitHub 令牌才能登记。
   - **工作流文件**:`.github/workflows/` 下的文件名,如 `release.yml`,区分大小写。
   - **部署环境**(可选,**强烈推荐**):如 `market`。不填的话,任何有仓库写权限的人推个分支改这个工作流就能发版;
     填了之后,再到 GitHub 仓库的 Settings → Environments 给该环境设审批人,或限定只允许发版标签部署 ——
     规则要与你的标签格式一致:标签是 `1.2.3` 就写 `[0-9]*.[0-9]*.[0-9]*`,是 `v1.2.3` 才写 `v*`。
     写错了不会报错,只会让每次发版都被环境挡住。

   一个仓库发多个插件时,在「同时登记到」里把其余插件一起勾上即可。

**工作流里加一个任务**(接在 5.3 的 `pack` 之后):

```yaml
  publish-market:
    needs: pack
    runs-on: ubuntu-latest
    environment: market          # 与登记的环境一致;没登记环境就删掉这行
    permissions:
      id-token: write            # 申请 OIDC 令牌必需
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

不装 CLI 也可以直接用 `curl` 申请 OIDC 令牌并上传:

```yaml
      - name: Publish to VelaShell market (curl)
        shell: bash
        run: |
          for vpx in dist/*.vpx; do
            token=$(curl -sSf -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
              "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=velashell-market" | jq -r .value)
            status=$(curl -sS -o resp.json -w '%{http_code}' -H "Authorization: Bearer $token" \
              -F "file=@$vpx" -F "releaseNotes=更新说明(Markdown,可选)" \
              https://market.easilynet.top/api/uploads/trusted)
            case "$status" in
              202) echo "$vpx 已进隔离区,检测通过后自动发布" ;;
              409) echo "$vpx 该版本已发布,跳过" ;;
              *)   cat resp.json; exit 1 ;;
            esac
          done
```

| 返回 | 含义 |
| --- | --- |
| `202` | 已进隔离区,检测通过后自动发布。结果在商店「我的上传」里看 |
| `409` | 该版本已发布。重跑同一个标签时就是这种情况,可以当成功处理 |
| `403` | 没有与令牌匹配的可信发布者:核对仓库、工作流文件名(区分大小写)与环境 |
| `404` | 商店里还没有这个插件:先手动上传首个版本 |
| `401` | 令牌无效,常见原因是 `audience` 不是 `velashell-market`,或 job 缺了 `id-token: write` |

`audience` 以商店「可信发布」抽屉里显示的为准(自行部署的商店可能改过)。
第一方插件仓库 velashell-plugins 的发布流水线用的就是这套,见它的 `.github/workflows/release.yml` 里的 `publish-market` 任务。

### 5.5 用 API 密钥发布(任何 CI、脚本)

如果你不在 GitHub Actions 上(例如 GitLab CI、Jenkins、本机脚本),或者除了推送外还需要自动化查询检测状态(`status`)或撤回已发布版本(`withdraw`),可以使用商店的 **API 密钥**。

| 维度 | 可信发布(5.4) | API 密钥(5.5) |
| --- | --- | --- |
| 是否需要长期存机密 | 不需要(OIDC 令牌分钟级过期) | 需要(保存为受保护的环境变量/机密) |
| 能做什么 | 仅上传新版本 | 按所选权限组合:`read` / `push` / `withdraw` |
| 适用平台 | GitHub Actions | 任何 CI、本机脚本、自动化工具 |
| 首个版本 | 须登录商店手动上传 | 须登录商店手动上传(不能认领新 id) |

**在商店生成 API 密钥:**

1. 先登录商店手动上传该插件的首个版本(API 密钥只能给名下已有插件推新版本,不能认领新 id)。
2. 进入商店「我的插件」页头点击 **API 密钥**(需要商店已开启 `ApiKeys:Enabled=true`),生成一把新密钥:
   - **插件范围**:尽量只选具体插件 id(如 `acme.snippets`)或发布者前缀(`acme.*`),必要时才选全部(`*`)。范围只在「插件存在且归你所有」之上收窄。
   - **权限**:常规 CI 只勾选 `push`(已隐含 `read`,可配合 `--wait` 轮询);`withdraw` 会把已发布版本从正式桶物理删除,非必要不要勾。
   - **有效期**:必填,默认 90 天,最长 365 天(无永久密钥)。到期前新建一把替换并吊销旧密钥即可。
3. 密钥明文(`vela_…`)**只在生成成功时显示一次**,立刻存进 CI 机密变量 `VELA_PLUGIN_API_KEY`。请将 API 密钥与包签名私钥(`.pem`)分开保管。

上传后的包与手动上传走完全相同的隔离与检测流水线,任何告警仍会转人工复核。

**示例一:GitHub Actions 使用 `VELA_PLUGIN_API_KEY`**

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

**示例二:通用 shell(GitLab CI / Jenkins / 本机脚本)**

```bash
export VELA_PLUGIN_API_KEY="vela_…"
dotnet tool install -g VelaShell.Plugin.Cli

set +e
vela-plugin push dist/acme.snippets-1.2.0.vpx --skip-duplicate --wait --json > result.json
rc=$?
set -e

case "$rc" in
  0) echo "已发布(或已跳过重复版本)" ;;
  2) echo "等待人工复核或仍在检测中,稍后运行 vela-plugin status acme.snippets@1.2.0 查看" ;;
  *) cat result.json; exit 1 ;;
esac
```

**示例三:不装 CLI,用 `curl` 直接调发布接口**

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

**状态与 CLI 退出码对照:**

| `state` | `final` | 含义 | CLI 退出码 |
| --- | --- | --- | --- |
| `pending` | `false` | 正在隔离区排队或检测中(含 `--wait` 超时) | `2` |
| `needs_review` | `false` | 命中告警,等待审核员人工复核(`--wait` 立即退出) | `2` |
| `published` | `true` | 已通过检测并上架 | `0` |
| `rejected` | `true` | 检测未通过(查看 `findings`) | `1` |
| `errored` | `true` | 检测引擎故障,可稍后重推同一个包 | `1` |
| `withdrawn` | `true` | 已撤回 | `1` |

**密钥泄露后的止损步骤:**

1. 立刻在商店「我的插件 → API 密钥」里**吊销**该密钥(吊销对下一个请求立即生效,不可恢复)。
2. 查看列表中该密钥的「最后使用」时间、来源地址与 User-Agent,判断是否发生异常调用。
3. 在「我的上传」或通过 `vela-plugin status <id>` 按 `publishedVia`(`apikey:<keyId>`)找出该密钥推过的版本,必要时立即撤回并轮换受影响的版本。

### 5.6 让脚本或 AI agent 管理自己的插件

如果希望自动化脚本或 AI agent 替你查审核进展或发版,请按最小权限与机器可读输出两条纪律配置:

- **最小范围与最小权限**:只查状态就只给 `read`;需要发版再给 `push`;除非确实需要自动撤回,否则**不要给 `withdraw`**。范围尽量收窄到具体插件 id 或前缀。
- **凭据只走环境变量**:把密钥放到 `VELA_PLUGIN_API_KEY`,绝不写进仓库文件、提示词或日志输出中。
- **始终使用 `--json` 与退出码判断结果**,不要去正则解析人读文本。推荐流程:
  1. 先运行 `vela-plugin status --json` 确认当前密钥有效、范围与权限符合预期;
  2. 运行 `vela-plugin push <pkg.vpx> --skip-duplicate --wait --json` 推送并等待检测;
  3. 退出码为 `2`(`needs_review` 或 `pending`)表示正在等人工复核或仍在检测,**不要循环重推同一个包**,把状态报告给人或稍后用 `vela-plugin status <id>@<version> --json` 复查;
  4. 退出码为 `1` 且 `state == "rejected"` 时直接读取 `findings` 定位原因;`state == "errored"` 为引擎故障,稍后可重试。
- **`withdraw` 是不可逆操作**:命令行要求显式传 `--yes` 且不做交互确认,只有收到明确指令并确认目标 `<id>@<version>` 后才能执行。
- 直接调用 HTTP 接口而非 CLI 时,完整端点与错误码清单见市场仓库的 [docs/api.md](https://github.com/VelaShell/velashell-markets/blob/main/docs/api.md)。

---

## 6. 发布前检查清单

- [ ] `id` 与已发布版本一致,`version` 已递增
- [ ] `apiLevel` / `minHostVersion` / `minSdkVersion` 与实际用到的 API 相符
- [ ] `displayName` / `description` / `author` / `license` / `homepage` 填好
- [ ] Release 构建,`vela-plugin doctor` 无阻断问题
- [ ] 包内没有 `VelaShell.PluginSdk.dll` / `Avalonia*.dll` / 密钥 / 凭据
- [ ] 已签名,`vela-plugin verify -k <公钥>` 通过
- [ ] 在**干净机器/干净数据根**上装过一次并跑通主流程
      (`vela-plugin dev run --data-root ~/.velashell-clean` 可以快速造一个干净环境)
- [ ] 更新说明写清了新增能力与行为变更
