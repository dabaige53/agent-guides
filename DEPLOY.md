# 在当前服务器部署或更新

把下面整段发给目标机上有终端权限的 Agent。首次部署和后续更新共用这一段。

```text
请直接在当前机器部署或更新 Magpie 和已启用的客户端。
唯一入口 https://github.com/dabaige53/agent-guides
解析 main 最新提交，固定本次 SHA，读取同一提交的 docs/deployment.md，
按其中的接收端流程执行，读取适用的 docs/harnesses/ 文件。
自动识别操作系统、桌面或无图形环境、安装情况与本机路径。
使用本机已配置的 Magpie S3。先预览，只接收已核准的远端更新。
保留本机凭据、权限、项目、未托管内容和平台差异，跳过 Hook。
缺少凭据时只提示我在本机安全完成接入。禁止上传或强制覆盖。
直接修复范围内的问题，完成后回读并报告版本、变更、未完成项与同步方向。
```

[部署步骤](docs/deployment.md) · [Codex](docs/harnesses/codex.md) · [Antigravity](docs/harnesses/antigravity.md) · [其他客户端](docs/harnesses/others.md)

S3 定时同步只处理 Magpie 已纳入同步的内容。仓库指南、客户端版本及设备专用设置有变化时，再执行一次上面的提示词。
