# 在当前机器部署或更新

你是当前机器的部署 Agent。按用户本次授权直接执行以下步骤。默认角色为接收端。只有明确指定的发布机可以向 S3 发布。

1. 使用 [agent-guides/main](https://github.com/dabaige53/agent-guides/tree/main)。每次从 main 重新取最新版本，记录执行时的提交。通过原始文本读取时，按 `https://raw.githubusercontent.com/dabaige53/agent-guides/main/` 解析本文的相对文件路径。下载失败时报告缺项，保留已验证的运行配置。
2. 先读取 [部署与同步](docs/deployment.md) 和 [更新检查](docs/updates.md)。识别 OS、架构、运行用户、服务环境、客户端版本、Magpie 状态、S3 方向及同步范围。检查是否有其他设备或进程正在发布。
3. 按已启用的客户端读取 [Codex](docs/harnesses/codex.md)、[Antigravity 和 CLI](docs/harnesses/antigravity.md) 或 [其他客户端](docs/harnesses/others.md)。核对 [共享正文](docs/AGENTS.md)、产品附加指令、角色、模型路由、MCP、环境变量及 [Skills 最新目录](https://github.com/dabaige53/dabaige-skills/tree/main/skills)。
4. 先备份，按部署步骤预览后接收允许的更新。保留本机凭据、路径、权限、项目和未托管内容。跳过 Hook。缺少凭据时请机主在本机安全完成接入。发生冲突时保留双方内容，继续其他独立检查。
5. 修复授权内可确认的问题，回读实际文件。报告仓库版本、S3 方向与差异、更新策略、失败项、已验证结果和备份位置。隐藏敏感信息。明确区分 GitHub 已发布、Magpie 已安装、S3 已同步和客户端已加载。
