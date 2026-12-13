# Agent 工作指南

**[一键部署提示词](DEPLOY.md)** · [服务器更新与 Magpie S3 发布](docs/deployment.md) · [Codex](docs/harnesses/codex.md) · [Antigravity](docs/harnesses/antigravity.md)

在目标机复制部署提示词。各服务器从这里读取协作规则，按本机环境接收 Magpie S3 配置。

配套 Skills 见公开仓库 [dabaige-skills](https://github.com/dabaige53/dabaige-skills)。工作流可直接查看 [wu-mode](https://github.com/dabaige53/dabaige-skills/tree/main/skills/workflow/wu-mode) 和 [Playbooks](https://github.com/dabaige53/dabaige-skills/tree/main/skills/workflow/wu-mode/playbooks)。

[行为规范](docs/AGENTS.md) 是各客户端共用的全局指令。将 [Codex 附加提示词](docs/codex-extra.md) 放入「仅给 Codex」。其他产品的专属规则也只追加到对应客户端。

按任务读取对应文件，同一对话复用已读内容。

| 任务 | 文件 |
| --- | --- |
| 日常回复 | [用词对照](docs/TERMS.md) |
| 区分相近概念 | [沟通术语](docs/GLOSSARY.md) |
| 搜索、引用、核对外部状态或判断操作权限 | [搜索与授权](docs/search-and-authorization.md) |
| 使用子代理、并行写入或隔离工作区 | [委派与隔离](docs/delegation.md) |
| 运行项目、使用浏览器或桌面应用 | [本地运行](docs/local-runtime.md) |
| 新增或修改测试、选择验证范围 | 全局指令中的「测试必要性、范围与标记」 |
| 设计或修改界面 | [wu-mode 的 UI Implementation](https://github.com/dabaige53/dabaige-skills/blob/490708798f2c1888f9c6a1565844bb380dd9b56e/skills/workflow/wu-mode/playbooks/ui-implementation.md) |

在全局指令中保留授权限制和文件索引。跨设备引用时固定到审查过的 Git 提交，更新前检查差异。这里的操作说明不授予执行权限。

尚未切换的客户端可继续使用旧版[测试指南](docs/testing.md)和[界面指南](docs/interface.md)。

## 子代理职责

先读[委派与隔离](docs/delegation.md)。角色文件包含名称、职责简介和提示词正文。部署时保留各自的模型、推理档位和工具权限。

- [worker](docs/roles/worker.md) · 完成主代理指定范围内的实现工作，保留其他人的改动并报告验证结果。
- [explorer](docs/roles/explorer.md) · 调查指定的代码库问题，返回相关证据和未解决的问题。
- [runner](docs/roles/runner.md) · 命令执行｜执行主代理指定的测试、构建、检查和脚本，返回退出码、耗时及关键日志；不编写代码、不修复问题、不扩大验证范围。
- [docs-researcher](docs/roles/docs-researcher.md) · 查证官方文档、API、版本差异与框架行为，区分文档事实与推断。
- [quick-search](docs/roles/quick-search.md) · 快速线上搜索、GitHub 上游检查与来源核验。
- [researcher](docs/roles/researcher.md) · 开展需要一手来源的专题研究，按指定范围交付带引用的 Markdown 文档。
- [think-hard](docs/roles/think-hard.md) · 独立分析复杂问题，检验假设、反例与替代方案。
- [document-writer](docs/roles/document-writer.md) · 文档书写：直接编写、修改并保存指定文档，由主代理检查文件和验收。
- [pr-agent](docs/roles/pr-agent.md) · 仅在用户明确要求时准备、发布或更新 Pull Request，不负责代码审查。
