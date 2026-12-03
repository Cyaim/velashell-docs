# AGENTS.md

> 给 AI 代理与新加入者的操作约定。**动手之前先读完本文件,以及它指向的文档。**

## 零、红线速查

> 最容易被漏掉的硬规则:动手前逐条对照,提交前再对一遍。细则见后文各节,与后文冲突时以后文为准。

1. **提交信息与 PR 描述不附加 AI 工具署名**:不加 `Co-Authored-By: Claude …`,也不加 `🤖 Generated with Claude Code` 之类的行。
2. **本仓库是全部文档的落点**:其它仓库改了行为、接口、配置项、命令行、构建流程或版本纪律时,对应文档改动要在这里提 PR,两个 PR 正文互相引用。
3. **改中文顺手改英文,反之亦然**:`zh/` 与 `en/` 文件一一对应,漏一边两棵树就开始漂。
4. **站内引用一律相对路径**;只有指向代码仓库里的文件(如宿主的 `DESIGN.md`、`plan.md`)才用绝对 URL。
5. **新增文件必须挂进索引**(分区 `README.md`、`zh|en/README.md`、仓库首页入口表),提交前检查相对链接可达,不留死链。
6. **版本横幅不要手改**:`sdk-reference.md`、`cli.md`、`dev-guide.md` 里的版本号由各代码仓库的 `scripts/Set-Version.ps1` 在发版时写入。
7. **不许用「自研」「自建」(英文 in-house)给东西贴标签**,同义招牌词也不行;直接写名字和具体事实。中英两侧同一条规矩。
8. **`dev` 上没有未合并的 PR 时,一律直接在 `dev` 提交,并从 `dev` 创建 PR 合并到 `main`**,不要为此另开 `feat/xxx` / `fix/xxx` 分支;PR 描述写明主要改动,以及是否涉及文档(涉及则附文档链接)。

## 一、开工前必读:velashell-docs

VelaShell 生态的**全部文档**集中在一个仓库:
**[VelaShell/velashell-docs](https://github.com/VelaShell/velashell-docs)**。
本仓库**不放** `docs/`、`docs-en/` —— 设计手册、开发规范与开发文档都在那边。

**在动任何代码之前**,先把下表中与你要改的部分相关的几篇读掉。跳过这一步直接改,
结果通常是两种:与既有设计冲突,或者重复实现一个已经存在的能力。

| 位置 | 内容 |
| --- | --- |
| [`zh/host/`](https://github.com/VelaShell/velashell-docs/tree/main/zh/host) | 宿主分层架构与依赖方向、工程化重构蓝图、交互与界面规格、快捷键参考、设置项审计,以及 SFTP / FTP / Telnet / 串口 / Redis / S3 / 系统密钥链等可行性调研 |
| [`zh/plugins/`](https://github.com/VelaShell/velashell-docs/tree/main/zh/plugins) | 插件系统设计蓝图 01–15(进程模型、IPC 协议、权限系统、UI 扩展、威胁模型、路线图)与[进度总览 STATUS](https://github.com/VelaShell/velashell-docs/blob/main/zh/plugins/STATUS.md) |
| [`zh/sdk/`](https://github.com/VelaShell/velashell-docs/tree/main/zh/sdk) | 插件契约 SDK 参考、SDK 仓库的发版流程 |
| [`zh/cli/`](https://github.com/VelaShell/velashell-docs/tree/main/zh/cli) | `vela-plugin` 命令行手册、CLI 仓库的发版流程 |
| [`zh/templates/`](https://github.com/VelaShell/velashell-docs/tree/main/zh/templates) | 插件开发指南、打包与发布、模板仓库的发版流程 |
| [`zh/ssh/`](https://github.com/VelaShell/velashell-docs/tree/main/zh/ssh) | 宿主的 SSH 库 VelaShell.Ssh:架构与原理(含净室论证)、行为规格 00–09、上手 |
| [`zh/xserver/`](https://github.com/VelaShell/velashell-docs/tree/main/zh/xserver) | 可嵌入的 X11 服务端库 VelaShell.XServer:架构、里程碑与排障 |

英文镜像在 [`en/`](https://github.com/VelaShell/velashell-docs/tree/main/en),与 `zh/` 同构。
[仓库首页](https://github.com/VelaShell/velashell-docs)有按「我想做什么」组织的快速入口表。

## 二、涉及文档的改动一律同步到 velashell-docs

**这是本文件最重要的一条。**

- 本仓库里**不新建** `docs/`、`docs-en/` 或任何成体系的文档目录。要写文档,去 velashell-docs 开 PR。
- 改了代码,而**行为、接口、配置项、命令行、构建流程或版本纪律**与现有文档对不上时,
  必须**同时**在 velashell-docs 提一个 PR 把文档改过来。两个 PR 在正文里互相引用,一起合。
  只改代码不改文档,等于让文档开始骗人 —— 而文档是别人照抄的。
- velashell-docs 的 `zh/` 与 `en/` 是**互为镜像**的两棵树,文件一一对应。改了中文就要改英文,
  反之亦然。漏一边,两棵树就开始漂。
- velashell-docs 内部的互相引用**一律走相对路径**(如 `../templates/dev-guide.md`),
  不要写回 GitHub 绝对 URL —— 文档集中到一个仓库,消掉的正是那种一改路径就断的跨仓库链接。
- **例外**:留在代码仓库里的少数几份文件不适用上述规则,因为它们服务的是「在这个仓库里写代码」
  这件事,搬走只会离使用场景更远。各仓库的例外清单见下面第三节。

## 三、本仓库:velashell-docs(文档本体)

**你正站在第一、二节说的那个仓库里。** 这里是 VelaShell 生态全部文档的所在,
其余仓库的所有文档改动最终都落到这棵树上。

### 目录结构

```
zh/            en/
  host/          host/        宿主(joesdu/VelaShell)的架构、规格与调研
  plugins/       plugins/     插件系统设计蓝图 01–15 与 STATUS
  sdk/           sdk/         插件契约 SDK 参考、发版流程
  cli/           cli/         vela-plugin 手册、发版流程
  templates/     templates/   插件开发指南、打包与发布、发版流程
  ssh/           ssh/         宿主的 SSH 库 VelaShell.Ssh 的架构、行为规格与上手
  xserver/       xserver/     可嵌入的 X11 服务端库 VelaShell.XServer 的架构、里程碑与排障
```

`zh/` 与 `en/` **同构**,文件一一对应。中文文件名在 `en/` 里换成对应的英文短横线名
(如 `会话导入.md` ↔ `session-import.md`),本来就是英文的文件名(如 `release-process.md`)两边相同。

### 改这里的规矩

- **改中文顺手改英文**,反之亦然。漏一边,两棵树立刻开始漂 —— 这是本仓库最容易犯的错。
- **跨区引用一律相对路径**(`../templates/dev-guide.md`、`../../en/sdk/`),
  不要写 GitHub 绝对 URL。文档集中到一起,消掉的正是那种跨仓库绝对链接。
  指向**代码仓库**里的文件(如宿主的 `DESIGN.md`、`plan.md`)才用绝对 URL。
- **新增文件要挂进索引**:所在分区的 `README.md`,必要时还有 `zh/README.md` / `en/README.md`
  与仓库首页的快速入口表。只丢一个孤儿文件进去,没人会找到它。
- 提交前跑一遍相对链接可达性检查,别留死链。
- **不许用「自研」「自建」(英文不许用 in-house)给东西贴标签**,换成同义的招牌词(自主研发 / 自有 / 自家 /
  原创 / home-grown / our own)也不行 —— 这两个词现在都不是褒义词,满篇「自研」「自建」只会显得在自夸。
  直接写名字和事实:「VT 终端引擎」而不是「自研 VT 终端引擎」,「宿主的 SSH 库 VelaShell.Ssh」
  而不是「自研 SSH 库」。确实需要强调「没用第三方库」时写**具体事实**:「零第三方停靠依赖」
  「不依赖 Dock.Avalonia」。「自建」表示自行部署时写「自行部署的商店」,表示自己创建时写
  「插件自己创建的控件」;唯一保留的是企业微信后台的官方菜单名「自建应用」。中英两侧同一条规矩。

### 版本横幅由别的仓库的脚本来改

`zh|en/sdk/sdk-reference.md`、`zh|en/cli/cli.md`、`zh|en/templates/dev-guide.md` 里的
版本号/`PackageReference` 片段,由**各自代码仓库**的 `scripts/Set-Version.ps1` 在发版时写入
(它们按 `-DocsRoot` / `$env:VELASHELL_DOCS` / 同级 `../velashell-docs` 找本仓库)。
**手工改这几处版本号通常是错的** —— 应该去对应仓库跑那个脚本,否则下次发版会被覆盖回去。

### 不在这里的文档

留在代码仓库的:各仓库的 `README.md` / `CONTRIBUTING.md` / `SECURITY.md`,
宿主的 [`DESIGN.md`](https://github.com/joesdu/VelaShell/blob/main/DESIGN.md)(被 XAML 注释与
单元测试按章节号引用)与 [`plan.md`](https://github.com/joesdu/VelaShell/blob/main/plan.md)(进展记录),
以及 velashell-markets 的 `docs/`(**尚未并入,待迁移**)。

### 提交约束

- **所有提交信息与 PR 描述都不要附加 Claude Code 等 AI 工具的作者信息** —— 不加 `Co-Authored-By: Claude …` 行,也不加 `🤖 Generated with Claude Code` 之类的署名。VelaShell 下所有仓库一致适用。
- **`dev` 分支上没有未合并的 PR 时,提交与建 PR 都走 `dev`**:直接在 `dev` 上提交,再从 `dev` 创建 PR 合并到 `main`,无需另开分支来合并。只有 `dev` 上已经有未合并的 PR、需要并行处理另一件独立的事时,才按 `feat/xxx` / `fix/xxx` 另开分支(`xxx` 为简短英文描述,不许用中文)。
