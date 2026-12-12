# Cogferry

Cogferry 基于开源项目 DeepSeek Harness 和 DS-Bot 构建，现已开放 Mac 和 Windows 测试版下载。DeepSeek Harness 提供桌面应用底座，Fei-Craft 的 DS-Bot 提供 Bot 会话能力。Cogferry 开发了邮件工作台，并把邮件问答接入墩墩私聊。当前公开提供测试安装包和使用说明，Cogferry 自有源码暂未公开。上游项目继续遵循各自的许可证。

Cogferry 把邮件工作台和 DS BOT 放在同一个桌面应用里。选中一封邮件，点「墩一下」就能请墩墩帮你读信，再到 DS BOT 里接着聊。此仓库提供由 Cogferry 项目打包的桌面安装程序和版本说明。

## 下载 Cogferry Test 1.2.0

本次发布为独立测试版（`v1.2.0-test.1`），可以和现有 Cogferry 同时安装。两个安装包都已包含桌面应用、邮件和 DS BOT 插件，直接运行安装程序即可。

| 你的电脑 | 下载 | 装好后从哪里打开 |
| --- | --- | --- |
| Apple 芯片 Mac，macOS 13 或更高版本 | [下载 Mac 测试版（.pkg）](https://github.com/duoduolius/cogferry-releases/releases/download/v1.2.0-test.1/Cogferry-1.2.0-Test2-macOS-arm64.pkg) | 双击安装包，按向导完成安装，再从「访达 → 应用程序」打开 **Cogferry Test**。 |
| Windows x64（Intel 或 AMD 64 位处理器） | [下载 Windows 测试版（.exe）](https://github.com/duoduolius/cogferry-releases/releases/download/v1.2.0-test.1/Cogferry-1.2.0-Test-Windows-x64.exe) | 双击下载的文件，按向导完成安装，再从桌面或开始菜单打开 **Cogferry Test**。 |

Mac 可从苹果菜单的「关于本机」查看芯片和系统版本。Windows 可从「设置 → 系统 → 系统信息」查看系统类型。本次 Mac 版修复了左上角窗口按钮与导航按钮重叠的问题。Windows 版将侧栏开关、最小化、最大化和关闭按钮排在同一行。

**安装时的系统提示**　Mac 测试包尚未使用 Developer ID 发行签名，也未经 Apple 公证，macOS 可能提示「Apple 无法验证」。Windows 测试包也未做发布者签名，系统可能显示「未知发布者」。使用单位管理的电脑时，请遵循单位的软件安装要求。[Apple 关于打开应用的说明](https://support.apple.com/zh-cn/102445)

## 首次打开与试用

1. 打开 **Cogferry Test**，在侧栏找到信封图标（邮件）和机器人图标（DS BOT）。第一次在这台电脑上使用独立测试版时，邮箱待连接，墩墩等待配置模型。安装包不含打包者的邮件、密钥、聊天记录或墩墩记忆。已用过独立测试版的用户，再次安装会继续使用自己的测试工作区。
2. 打开 **DS BOT → 墩墩**，按提示登录自己的模型账号、填写自己的 API Key，或在设置里配置可用模型。问答会调用你选定的模型服务，试用时可准备一封无敏感内容的测试邮件。
3. 在**邮件**里连接自己的测试邮箱。打开一封测试邮件，点「墩一下」，问「这封邮件要我做什么？」。收到与邮件内容相符的回答后，点「在 DS Bot 中查看」。能看到刚才的问题和回答，并能接着追问，就说明邮件和墩墩已经连通。

## 第三方许可与字体

2026 年 12 月 12 日更新了两个安装包，保留原下载地址。部分导航和邮件图标改用 Lucide，安装包补充了第三方许可证、NOTICE、字体来源及对应库的源码获取说明。安装后可离线查看。

- **Mac** 在「访达 → 应用程序」中右键点 Cogferry Test，选「显示包内容」，打开 `Contents/Resources/ThirdParty/NOTICE.txt`。
- **Windows** 按 `Win + R`，粘贴 `%LOCALAPPDATA%\Programs\Cogferry Test\resources\ThirdParty` 并回车，打开 `NOTICE.txt`。
- 在同一目录下，`Plugins/Fonts` 收录邮件和 Bot 字体说明，`Runtime` 收录宿主依赖与字体声明，`Native/NATIVE-SOURCES.md` 提供第三方库的版本、源码、补丁和构建信息。

## 内容来源与致谢

| 内容 | 来源及本版改动 |
| --- | --- |
| 桌面应用底座 | 基于 DeepSeek 团队的 **DeepSeek Harness 0.2.3-alpha.4**（MIT）。Cogferry 在此基础上适配了窗口顶栏、品牌标识和独立测试工作区，并制作了两平台安装程序。[上游项目](https://github.com/deepseek-ai/deepseek-harness) · [上游许可证](https://github.com/deepseek-ai/deepseek-harness/blob/master/LICENSE) · [上游第三方依赖声明](https://github.com/deepseek-ai/deepseek-harness/blob/master/THIRD_PARTY_NOTICES.md) |
| DS BOT 与墩墩 | Bot 插件基于 **Fei-Craft 的 DS-Bot 0.4.9**（Apache-2.0），随附 **deep-view 0.1.2**（Apache-2.0）。Cogferry 在上游 Bot 会话能力上接入了邮件里的墩墩，使邮件问答可以进入同一个私聊。[DS-Bot 原版发布](https://github.com/Fei-Craft/DS-Bot/releases/tag/v0.4.9) · [deep-view](https://github.com/Fei2411/deep-view) |
| 邮件工作台 | Cogferry 项目的邮件插件负责邮箱操作和「墩一下」入口，与适配后的 DS BOT 一同打成组合插件 1.1.0。邮件连接、解析和发送使用 [ImapFlow](https://github.com/postalsys/imapflow)、[MailParser](https://github.com/nodemailer/mailparser) 和 [Nodemailer](https://github.com/nodemailer/nodemailer)。 |
| 界面、字体和图标 | 邮件界面使用 Affect UI（含 Pro 组件），并复用 shadcn/ui、Radix 和微软 RoosterJS 编辑器。界面图标包括 Lucide、Lucide Animated 和 Hugeicons，字体使用 Inter。各项素材及组件沿用各自的许可。[Affect UI](https://www.affectui.com/) · [shadcn/ui](https://ui.shadcn.com/) · [Radix](https://www.radix-ui.com/) · [RoosterJS](https://github.com/microsoft/roosterjs) · [Lucide](https://lucide.dev/) · [Lucide Animated](https://github.com/pqoqubbw/icons) · [Hugeicons](https://hugeicons.com/) · [Inter](https://rsms.me/inter/) |
| 应用名称与 Logo | 应用名和黑底白线 Logo 沿用「知渡 Cogferry」项目的品牌素材。 |

## 反馈问题

请注明使用的是 Mac 还是 Windows、系统版本、测试版标签，以及从哪一步开始出现问题。附截图前请遮住邮箱地址、邮件正文、API Key 和聊天内容。[提交问题](https://github.com/duoduolius/cogferry-releases/issues)
