# Lantoo

蓝图是一款用于整理素材、拉片、解析镜头和制作分镜板的桌面应用。

## 0.1.0 公测 26

[macOS · Apple 芯片](https://github.com/Marting5627/Lantoo/releases/download/desktop-v0.1.0-beta.26/Lantoo-0.1.0-beta.26-arm64.dmg)　·　[Windows · x64](https://github.com/Marting5627/Lantoo/releases/download/desktop-v0.1.0-beta.26/Lantoo-Setup-0.1.0-beta.26-x64.exe)　·　[AI 插件](https://github.com/Marting5627/Lantoo/releases/download/ai-v0.2.18-beta.1/Lantoo-AI-0.2.18.zip)　·　[Chrome 离线包](https://github.com/Marting5627/Lantoo/releases/download/chrome-v0.1.14-beta.1/Lantoo-Chrome-0.1.14.zip)

Mac 应用和安装镜像已通过 Apple 公证。Windows x64 版已在 Windows 云端环境完成安装及交互测试，尚未签署 Authenticode，系统可能提示未知发布者。

[从 Chrome 应用商店安装网页收藏扩展](https://chromewebstore.google.com/detail/lantoo/dnabgdkeilelahjdnfaofhficgijlpbb)

[查看全部版本与 SHA-256 校验清单](https://github.com/Marting5627/Lantoo/releases)

## 选择安装包

标有 **Pre-release** 的版本供公测使用。正式版会单独发布。请在对应版本的 **Assets** 中下载文件。

| 平台 | 文件 | 安装方式 |
| --- | --- | --- |
| macOS 15 及以上，Apple 芯片 | `.dmg` | 打开后将 Lantoo 拖入「应用程序」 |
| Windows x64 | `.exe` | 打开安装向导，按提示选择目录 |
| Codex、Antigravity | `Lantoo-AI-*.zip` | 在「设置 → 插件与连接」点对应客户端右侧的「一键部署」。也可解压后按包内说明安装 |
| Chrome | `Lantoo-Chrome-*.zip` | 解压后保留文件夹，在 `chrome://extensions` 开启开发者模式，点「加载已解压的扩展程序」，选择含 `manifest.json` 的目录 |

## 第一次使用

首次打开空资料库时，跟随高亮提示浏览素材、内容分析、解析库、分镜板和插件设置。可用「上一步」「下一步」浏览，或点「跳过」。完成或跳过后，下次启动会直接进入工作区。需要重看时，前往「本地账户 → 设置 → 关于 → 重新显示新手引导」。

点击「开始使用」直接进入「全部」。可以点「导入素材」选择图片和视频，也可以从访达或文件资源管理器把文件拖进素材区。想先试一试，点「打开示例素材」即可。

双击视频，或选中视频后按空格即可播放。把鼠标放在缩略图上左右移动可以预览，停下时画面定格。

## 从 Eagle 导入图片和视频

打开 Eagle 并选择资料库。在 Lantoo 的「设置 → 实验功能」开启 Eagle，再从「素材 → Eagle」浏览文件夹、搜索或双击预览。点「导入 Lantoo」保存副本，点「解析」可直接保存副本并进入图片解析或视频拉片。Eagle 原件会保留。切换 Eagle 资料库后请点「刷新」。

## 连接 AI 客户端

AI 插件 0.2.18 支持 Codex 和 Antigravity。升级建议先安装公测 26，再从「设置 → 插件与连接」点击对应客户端的「检查并更新」。更新后请在新会话里连接 `lantoo`。

在「设置 → 插件与连接」选择要用的客户端。每次只部署所选项。Lantoo 会复用可用的 Node.js，缺少时下载到自己的工具目录。

- **Codex**　展开 OpenAI，确认已安装 Codex 并启用 `codex` 命令行工具，再点 Codex 右侧的「一键部署」。
- **Antigravity**　点「一键部署」。缺少 `agy` 时，Lantoo 会一并安装。
- **ChatGPT**　展开 OpenAI，点 ChatGPT 右侧的「一键部署」或「启动连接」。按提示在本机输入隧道信息，在 ChatGPT 中完成授权。

在新聊天中发送「连接 Lantoo，打开素材」。在「素材」里跨页勾选，点「引用素材」将简名加入草稿，确认后再发送。遇到重名可逐项选择。访问本地目录或 Eagle 需单独授权。

可以指定单镜、多镜或整片解析。若从桌面发起，请回到已接通的聊天发送「继续解析」。在「解析」页点选镜头，双击打开预览。绿色标记表示已有解析，点「查看解析」核对详情。点星标或「收藏」写入解析库，未解析的镜头会跳过。

Chrome 商店版与离线版只需保留一种。使用早期私测版的用户请先停用旧扩展。

## 软件更新

首次使用 0.1.0 时，请从本页手动安装。之后，桌面端每 24 小时最多在启动时自动检查一次，也可以在「设置 → 关于」点击「检查更新」。在公测 26 中，Mac 选择「自动更新」前请先保存工作。下载并校验通过后会安装和重启。Windows 选择「安装更新」后，下载并校验安装包，再打开安装向导。公测版可更新至正式版，正式版只接收后续正式版。

## 版本与许可

桌面应用和插件分别发布。每个版本随附 SHA-256 校验值。此仓库用于分发 Lantoo 闭源软件，所有权利保留。第三方组件遵循各自的许可条款。
