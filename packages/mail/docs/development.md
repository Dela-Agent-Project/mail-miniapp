# 开发、检查与发布

使用 `.node-version` 指定的 Node 和 `npm ci` 锁定依赖。开发脚本不打开浏览器，不操作用户的邮箱账号。

`npm run check` 执行 TypeScript、源码边界、Oxlint、Oxfmt 和后端测试。测试启动回环地址上的 TLS IMAP / SMTP 服务，使用仓库内公开的测试证书和虚构账号；测试子进程单独信任该证书。生产连接仍校验证书。HTML 测试只在 Node DOM 环境中解析文档，不运行浏览器。

用户已同意两个 `jsx-a11y/prefer-tag-over-role` 局部例外：富文本 `contentEditable` 的 textbox，以及可键盘调节的 separator。原因写在原位置，其余规则照常执行。

## 安装成品

```sh
npm run build
npm run package
npm run verify:package
```

构建时生成浏览器页面及独立 Node bundle。打包时复制官方目录结构，生成 Mail 图标与完整第三方许可证。校验器直接启动成品入口，通过 HTTP 和兼容宿主的旧版 MCP 客户端检查资源、工具、输入边界和退出。

不要手改 `packages/mail` 或打包输出；改源码后重新生成。凭据、`.env`、`output`、`node_modules` 不提交。测试用 `localhost-key.pem` 是公开的本地测试密钥，不能用于生产服务。

## CI / CD

`Check` 在 push、PR、手动触发和可复用工作流中运行。Windows runner 使用固定 Node 版本和 npm 锁文件，依次执行检查、构建、打包、成品验证，再确认生成结果与已提交成品完全一致。GitHub Actions 固定到提交 SHA。

`Release` 由 `v*` 标签触发，先调用同一套 `Check`。通过后核对标签与成品版本，再从这个提交中的成品目录生成 ZIP 和 SHA256，创建 GitHub **草稿 Release**。普通检查只有读取仓库的权限；创建 Release 的单独 job 才有写入权限。

正式发布前核对 [端到端验收](acceptance.md)，再发布草稿。公开版本不会被流水线覆盖；修改需增加版本号。根 `package.json`、插件声明和成品版本保持一致。发布 ZIP 直接从 Git 生成，使用 `core.autocrlf=false`，保证跨平台下载校验一致。

## 维护边界

前端独立复制，不会自动跟随 Dela 更新。上游调整时按组件对照，保留这里的 HTTP、账号隔离、发送记录和 HTML 安全处理。协议兼容优先交给 ImapFlow 与 Nodemailer；升级依赖后需跑后端测试和成品验证，再进行真实邮箱验收。
