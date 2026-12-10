# 邮箱 Mini App

在 MiniMax Code 桌面版中连接自己的 IMAP / SMTP 邮箱。界面、写信编辑器和邮件解析复用 [Dela](https://github.com/Chang-Yo/Dela)，应用独立运行，没有交大预设，也不依赖 Dela 安装。

[![Check](https://github.com/Dela-Agent-Project/mail-miniapp/actions/workflows/check.yml/badge.svg)](https://github.com/Dela-Agent-Project/mail-miniapp/actions/workflows/check.yml)

## 安装

需要 MiniMax Code 桌面版 **3.1.20 或更新版本**。

- GitHub 安装地址：`https://github.com/Dela-Agent-Project/mail-miniapp/tree/main/packages/mail`。
- 固定版本安装：在地址中把 `main` 换成对应版本标签，例如 `v0.1.0`。
- ZIP 安装：从 [Releases](https://github.com/Dela-Agent-Project/mail-miniapp/releases) 下载成品包。`SHA256SUMS.txt` 可用于核对下载文件。
- 本地安装：选择仓库的 `packages/mail`，不是源码根目录。成品已包含页面、Node 依赖、MCP 和 Skill，使用者无需安装 Node 或运行 npm。

安装后打开「邮箱」，填写邮箱地址、登录用户名、密码或应用授权码，以及 IMAP / SMTP 主机名和端口。主机名不带 `https://` 或路径。用户名留空时使用邮箱地址；SMTP 可以使用单独的登录信息。

选择服务商要求的 SSL / TLS 或 STARTTLS。STARTTLS 必须成功升级到加密连接，证书校验不会关闭。常见端口为 IMAP TLS 993、IMAP STARTTLS 143、SMTP TLS 465、SMTP STARTTLS 587，**具体以你的邮箱服务商说明为准**。

点击「连接并同步」会验证 IMAP 和 SMTP 登录，不发送测试邮件。如果服务商已经自动保存已发送邮件，可关闭“发送后保存副本”。需要 OAuth 专用登录的账号暂不支持；服务器地址和端口不能替代 OAuth 授权。

## 能力

- Dela 的文件夹、邮件列表、阅读三栏布局；窄窗口切换列表和正文，支持拖动分栏。
- 每个文件夹缓存最近 300 封邮件，收件箱预读最新 10 封正文，其余按需读取。
- 搜索已缓存的主题、发件人和已有预览；搜索范围不是完整服务器邮箱。
- 阅读纯文本和 HTML、回复、富文本写信、插入图片、附件上传与下载。
- 本地草稿、本地回收站、恢复与清空；删除操作不删除服务器上的邮件。服务器草稿箱与回收站仍可浏览。
- 发送前持久化记录，避免重复提交和重启后重发。部分收件人失败会明确提示；服务器响应丢失时要求先核实投递情况。
- 可选通过 IMAP 保存已发送副本；副本保存失败不会重发邮件。

首版一次连接一个账号。切换账号会隔离缓存；退出删除登录凭据，邮件缓存与本地草稿仍保留在本机。正文读取上限 2 MB；单个附件 10 MB，每封邮件附件合计 20 MB；附件暂存合计 200 MB，本地草稿最多 200 份。大邮件请通过服务商网页查看。

## Agent、MCP 和 Skill

在 MiniMax 的**本地会话**中通过 `@` 挂载「邮箱」，宿主会挂载包内 MCP 和 `mail` Skill。安装应用本身不会自动把邮件提供给每个会话。

工具包括 `mail_status`、`list_mail_folders`、`search_mail`、`read_mail`、`sync_mail`、`list_mail_drafts`、`prepare_email`。Agent 可查信、读正文、列出附件信息和准备文字草稿。MCP 没有发信、删除邮件或读取密码的工具。附件发送由用户在写信界面添加。

例如：“查找最近的会议邮件”“总结这封邮件”“准备一份回复草稿”。生成后在「本地草稿」打开，核对收件人、正文与附件，再手动发送。

## Tested environment

目标宿主为 MiniMax Code **3.1.20 或更新版本**。自动检查使用 Windows、Node 24.21.0、本地 TLS IMAP / SMTP 测试服务和 HTTP / MCP 客户端；页面与真实邮箱由用户按 [验收清单](docs/acceptance.md) 端到端确认。测试不使用 computer use 或浏览器自动化。

## Data & access

Windows 使用当前系统账号的 DPAPI 加密保存邮箱凭据。macOS 等其他系统仅在当前运行内存中保留凭据，关闭后需重新连接。密码不进入命令行参数、日志、MCP 结果或安装包。

邮件缓存、草稿和附件保存在 MiniMax 提供的应用数据目录；它们是本机普通文件，**没有整体加密**，应随系统用户目录一起保护。不要把这个目录上传到 GitHub。收到的 HTML 经过清理，在隔离的 iframe 中显示；远程图片默认关闭，可按邮件手动加载。

## 开发与验收

```sh
npm ci
npm run check
npm run build
npm run package
npm run verify:package
```

使用 React、TypeScript、Tailwind、ImapFlow、Nodemailer、Oxc。目录、复制来源、后台测试和发布流程见 [开发文档](docs/development.md)、[架构说明](docs/architecture.md) 和 [端到端验收](docs/acceptance.md)。

按 [GPL-3.0-only](LICENSE) 发布。Dela 与 UI 原作者署名见 [NOTICE](NOTICE)，依赖许可证随安装包提供。
