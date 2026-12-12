# Agent 工作指南

按任务读取对应文件，同一对话复用已读内容。

| 任务 | 文件 |
| --- | --- |
| 日常回复 | [用词对照](docs/TERMS.md) |
| 区分相近概念 | [沟通术语](docs/GLOSSARY.md) |
| 搜索、引用、核对外部状态或判断操作权限 | [搜索与授权](docs/search-and-authorization.md) |
| 使用子代理、并行写入或隔离工作区 | [委派与隔离](docs/delegation.md) |
| 运行项目、使用浏览器或桌面应用 | [本地运行](docs/local-runtime.md) |
| 新增或修改测试、选择验证范围 | 全局指令中的「测试必要性、范围与标记」 |
| 设计或修改界面 | [wu-mode 的 UI Implementation](https://github.com/dabaige53/dabaige-skills/blob/4401ceb463b34a07298d9def2be0575cd7d0afac/skills/workflow/wu-mode/playbooks/ui-implementation.md) |

在全局指令中保留授权限制和文件索引。跨设备引用时固定到审查过的 Git 提交，更新前检查差异。这里的操作说明不授予执行权限。

尚未切换的客户端可继续使用旧版[测试指南](docs/testing.md)和[界面指南](docs/interface.md)。
