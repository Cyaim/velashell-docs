# 插件工具链文档

English: [`../../en/cli/`](../../en/cli/)

| 文档 | 内容 |
| --- | --- |
| [cli.md](cli.md) | **`vela-plugin` 手册**:从插件商店装/升/卸(`install` / `update` / `list`)、推送 / 撤回 / 查状态(`push` / `withdraw` / `status`)、开发内环(`dev init`)、体检(`doctor`)、校验/打包/签名、宿主启动参数 |
| [release-process.md](release-process.md) | **`velashell-plugin-cli` 怎么发版**:Release 流程、NuGet 可信发布配置、两个跨仓库旋钮 |

对应仓库:[velashell-plugin-cli](https://github.com/VelaShell/velashell-plugin-cli)
(`VelaShell.Plugin.Cli`、`VelaShell.PluginSdk.Build`)。

## 相关

[开发指南](../templates/dev-guide.md)(教程式,写第一个插件)·
[打包与发布](../templates/publishing.md)(`.vpx`、签名、发到插件商店)·
[SDK 参考](../sdk/sdk-reference.md)(契约表面、能力域一览)

插件系统的**架构蓝图**在 [`../plugins/`](../plugins/)。
