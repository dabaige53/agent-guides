# Antigravity 与 Antigravity CLI

1. 分别从 `magpie ls` 识别桌面端和 CLI。只对已启用的入口读取 `magpie antigravity` 或 `magpie agy`，记录本机设置文件路径和当前模型。无图形环境只处理 CLI。
2. 通过 Library 查看两端实际读取的指令文件。若共用 GEMINI.md，只写入和核验一次「行为规范」。检查是否混入 Codex 提示词。仅适用于单端的设置放在对应客户端原生配置内，避免通过同一文件影响另一端。
3. 分别核对模型选择、登录方式和网关。保留客户端原有的官方登录或 Magpie 接入方式。桌面端未指定模型时先确认当前来源。CLI 模型和桌面端模型独立核查。
4. 按各自的 Library 分配检查 Skills 与 MCP。保留本机认证、项目目录、扩展和权限。跳过 fast-tools、会话启动 Hook 和浏览器操作。检查现有配置能否解析，报告需重新加载的入口。
