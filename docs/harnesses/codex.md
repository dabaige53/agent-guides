# Codex

- 通过 `codex --version`、`magpie codex` 和 `magpie models codex` 核对版本、当前模型、档位、网关和目录。检查 CODEX_HOME 与 Magpie 指向同一位置，缺省使用用户目录下的 .codex。解析 config.toml，保留设备、项目和权限设置。
- [共享正文](../AGENTS.md) 后仅追加 [Codex 提示词](../codex-extra.md)。检查 AGENTS.md 管理区块、现有 Skill 路径和启动告警。已启用且路径失效的 Skill 先核对来源和分配。
- Python 优先项目环境。需要本机解释器时检查 Python 3.11+ 和执行权限，将本机绝对路径配置在 shell_environment_policy.set 的 WU_PYTHON 中。公共指南按 main 分支链接读取。避免将本机路径带到其他设备。
- 按版本核对 agents.enabled、agents.max_concurrent_threads_per_session 和 features.multi_agent_v2.enabled。现有基线依次为 true、5、false。检查旧 features.multi_agent、重复 Runner 及全局模型覆盖。仅对当前版本明确兼容的字段做变更。
- 对照 [角色目录](../roles/) 中的 worker、explorer、runner、docs-researcher、quick-search、researcher、think-hard、document-writer 和 pr-agent，逐个核对名称、说明和正文。default 继承父会话。模型、档位与分配取自 Magpie S3，保留额外角色。
- 若使用 group/runner，用 `magpie group runner` 和对应下游组核对实际候选、顺序及可用性。菜单隐藏和路由缺失分开判断。保持供应商和订阅边界。
