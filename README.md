# Lantoo

蓝图是一款用于整理素材、拉片、解析镜头和制作参考板的桌面应用。

[下载软件和插件](https://github.com/Marting5627/Lantoo/releases)

## 选择安装包

标有 **Pre-release** 的版本供公测使用。正式版会单独发布。请在对应版本的 **Assets** 中下载文件。

| 平台 | 文件 | 安装方式 |
| --- | --- | --- |
| macOS 15 及以上，Apple 芯片 | `.dmg` | 打开后将 Lantoo 拖入「应用程序」 |
| Windows x64 | `.exe` | 打开安装向导，按提示选择目录 |
| Codex、Antigravity | `Lantoo-AI-*.zip` | 推荐在 Lantoo「设置 → 插件与连接」点「安装」。也可以解压后按包内说明安装 |
| Chrome | `Lantoo-Chrome-*.zip` | 解压后保留文件夹，在 `chrome://extensions` 开启开发者模式，点「加载已解压的扩展程序」，选择含 `manifest.json` 的目录 |

先启动 Lantoo，再连接插件。AI 插件需要 Node.js 22.12 或更高版本，以及对应的命令行工具 `codex` 或 `agy`。重开客户端会话，发送「请调用 lanto_get_guide，报告连接状态和插件版本」即可核对连接。

Chrome 商店版通过审核并发布后可[通过链接安装](https://chromewebstore.google.com/detail/dnabgdkeilelahjdnfaofhficgijlpbb)。同一浏览器个人资料选择一种安装方式。使用早期私测版的用户，请先停用旧扩展。

## 版本与许可

桌面应用和插件分别发布。每个版本随附 SHA-256 校验值。此仓库用于分发 Lantoo 闭源软件，所有权利保留。第三方组件遵循各自的许可条款。
