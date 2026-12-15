# Lantoo

蓝图是一款用于整理素材、拉片、解析镜头和制作参考板的桌面应用。

## 0.1.0 公测 1

[macOS · Apple 芯片](https://github.com/Marting5627/Lantoo/releases/download/desktop-v0.1.0-beta.1/Lantoo-0.1.0-beta.1-arm64.dmg)　·　[Windows · x64](https://github.com/Marting5627/Lantoo/releases/download/desktop-v0.1.0-beta.1/Lantoo-Setup-0.1.0-beta.1-x64.exe)　·　[AI 插件](https://github.com/Marting5627/Lantoo/releases/download/ai-v0.1.0-beta.1/Lantoo-AI-0.1.0.zip)　·　[Chrome 扩展](https://github.com/Marting5627/Lantoo/releases/download/chrome-v0.1.0-beta.1/Lantoo-Chrome-0.1.0.zip)

Mac 安装包已通过 Apple 公证。Windows 安装包尚未进行 Authenticode 签名和真机安装验收。

[查看全部版本与 SHA-256 校验清单](https://github.com/Marting5627/Lantoo/releases)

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

## 软件更新

首次使用 0.1.0 时，请从本页手动安装。之后，桌面端每 24 小时最多在启动时自动检查一次，也可以在「设置 → 关于」点击「检查更新」。发现新版本时，先确认下载，校验通过后再选择是否打开安装包。公测版可更新至正式版，正式版只接收后续正式版。

## 版本与许可

桌面应用和插件分别发布。每个版本随附 SHA-256 校验值。此仓库用于分发 Lantoo 闭源软件，所有权利保留。第三方组件遵循各自的许可条款。
