# Lantoo

蓝图是一款用于整理素材、拉片、解析镜头和制作参考板的桌面应用。

## 0.1.0 公测 3

[macOS · Apple 芯片](https://github.com/Marting5627/Lantoo/releases/download/desktop-v0.1.0-beta.3/Lantoo-0.1.0-beta.3-arm64.dmg)　·　[Windows · x64](https://github.com/Marting5627/Lantoo/releases/download/desktop-v0.1.0-beta.3/Lantoo-Setup-0.1.0-beta.3-x64.exe)　·　[AI 插件](https://github.com/Marting5627/Lantoo/releases/download/ai-v0.2.2-beta.1/Lantoo-AI-0.2.2.zip)　·　[Chrome 扩展](https://github.com/Marting5627/Lantoo/releases/download/chrome-v0.1.0-beta.1/Lantoo-Chrome-0.1.0.zip)

Mac 安装包已通过 Apple 公证。Windows 安装包尚未进行 Authenticode 签名和真机安装验收。

[查看全部版本与 SHA-256 校验清单](https://github.com/Marting5627/Lantoo/releases)

## 选择安装包

标有 **Pre-release** 的版本供公测使用。正式版会单独发布。请在对应版本的 **Assets** 中下载文件。

| 平台 | 文件 | 安装方式 |
| --- | --- | --- |
| macOS 15 及以上，Apple 芯片 | `.dmg` | 打开后将 Lantoo 拖入「应用程序」 |
| Windows x64 | `.exe` | 打开安装向导，按提示选择目录 |
| Codex、Antigravity | `Lantoo-AI-*.zip` | 在「设置 → 插件与连接」点对应客户端右侧的「一键部署」。也可解压后按包内说明安装 |
| Chrome | `Lantoo-Chrome-*.zip` | 解压后保留文件夹，在 `chrome://extensions` 开启开发者模式，点「加载已解压的扩展程序」，选择含 `manifest.json` 的目录 |

## 从 Eagle 导入图片和视频

打开 Eagle 并选择资料库。在 Lantoo 的「设置 → 实验功能」开启 Eagle，再从「素材 → Eagle」浏览文件夹、搜索或双击预览。点「导入 Lantoo」保存副本，点「解析」可直接保存副本并进入图片解析或视频拉片。Eagle 原件会保留。切换 Eagle 资料库后请点「刷新」。

## 连接 AI 客户端

AI 插件 0.2.2 同时包含 Codex 和 Antigravity。整片聊天需要配套的桌面版，单独更新插件不会新增桌面入口。

在「设置 → 插件与连接」选择要用的客户端。每次只部署所选项。Lantoo 会复用可用的 Node.js，缺少时下载到自己的工具目录。

- **Codex**　展开 OpenAI，确认已安装 Codex 并启用 `codex` 命令行工具，再点 Codex 右侧的「一键部署」。
- **Antigravity**　点「一键部署」。缺少 `agy` 时，Lantoo 会一并安装。
- **ChatGPT**　展开 OpenAI，点 ChatGPT 右侧的「一键部署」或「启动连接」。按提示在本机输入隧道信息，在 ChatGPT 中完成授权。

连接后，打开客户端新会话，发送「请调用 lanto_get_guide，报告连接状态和插件版本」。

Chrome 商店版通过审核并发布后可[通过链接安装](https://chromewebstore.google.com/detail/dnabgdkeilelahjdnfaofhficgijlpbb)。同一浏览器个人资料选择一种安装方式。使用早期私测版的用户，请先停用旧扩展。

## 软件更新

首次使用 0.1.0 时，请从本页手动安装。之后，桌面端每 24 小时最多在启动时自动检查一次，也可以在「设置 → 关于」点击「检查更新」。发现新版本时，先确认下载，校验通过后再选择是否打开安装包。公测版可更新至正式版，正式版只接收后续正式版。

## 版本与许可

桌面应用和插件分别发布。每个版本随附 SHA-256 校验值。此仓库用于分发 Lantoo 闭源软件，所有权利保留。第三方组件遵循各自的许可条款。
