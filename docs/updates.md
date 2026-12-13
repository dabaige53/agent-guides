# 远程更新检查

每次部署和日常更新均执行。先查询当前版本的帮助，逐项记录状态。保留已有策略，改变自动更新范围、登录方式或重启服务前确认影响。

## Magpie 程序

- 用 `magpie --version`、`magpie update channel`、`magpie update auto` 查看运行版本、通道、检查周期和下载策略。用 `magpie update check` 查询可用版本。分别记录已下载和当前运行版本。
- 根据本机帮助确认 stable、daily、every 及 notify、download。无人值守服务器核实后台服务实际运行、启动用户和日志。升级先在一台设备验证网关、客户端和 S3 预览，再安排其他设备。保留升级前版本及配置备份。
- 分别检查客户端、插件、MCP 可执行文件和依赖版本。逐项记录实际运行版本。

## Skills 上游与发布

1. 查看 [定时工作流](https://github.com/dabaige53/dabaige-skills/actions/workflows/update-skills.yml)。当前计划为每日 UTC 00:00，实际启动可能延迟。工作流基于注册清单更新，直接提交 main。失败时核对每个条目的状态和已推送的提交，部分成功的项目可能已发布。
2. Git 来源为 `https://github.com/dabaige53/dabaige-skills.git`，分支为 `main`。[目录入口](https://github.com/dabaige53/dabaige-skills/tree/main/skills) 用于浏览。单项来源为 `https://github.com/dabaige53/dabaige-skills/tree/main/skills/<分类>/<名称>`，确认目录内有 SKILL.md。HEAD 仅在仓库默认分支仍为 main 时与它一致。旧子模块提交仅供追溯。
3. 在发布机核对 Library 中的来源、当前内容、已分配客户端和本地编辑标记。新增来源明确选择 main。用 `magpie library skill update <名称>` 定向更新获准的条目。保留本地编辑，遇到上游删除或重命名先核实。检查实际文件、附属脚本、链接和分配，再按[发布步骤](deployment.md#发布步骤)同步。
4. 在 Library 的 Skills 设置中查看自动更新。命令 `magpie library skill auto-update on` 和 `off` 影响多个 GitHub 或 Git 来源。仅当所有相关来源均获准自动更新时才开启。部分来源获准时按名称更新。接收端先核对 S3 是否包含 Skills，避免多个来源同时改写同一目录。

## pstack 新增提醒

每日更新工作流中的 [discover-pstack](https://github.com/dabaige53/dabaige-skills/blob/main/scripts/discover_pstack.py) 独立比对 cursor/plugins 和 backnotprop/pstack 的 main 分支。按本仓库配套 Skills 的实际文件和改名登记判断是否已收录。已知缺项 `make-bot-ui` 继续跳过。

同一批新增项合并到一条 [GitHub Issue](https://github.com/dabaige53/dabaige-skills/issues)，分配给仓库所有者。保留正文中的隐藏标记用于去重，关闭后仍生效。根据需要决定是否引入。检查失败时查看对应任务日志，自动更新和新增发现分别验收。

## S3 与远程协作

- 分别检查 `magpie s3`、`magpie s3 preview`、最后成功时间、定时周期、follow 状态和服务是否在线。自动同步依赖运行中的后台进程。超过一个周期仍未更新时检查网络、时钟、服务用户、权限、同步范围及冲突。
- 发布前核对远端和本机版本，同一时段只由一台发布机写入。预览后若有新提交、另一台设备上传或自动同步介入，重新预览。接收端遇到上传方向时暂停。
- 在私有记录中保存设备别名、系统、角色、运行版本、来源提交、最近同步时间、失败原因及上次可用版本。回退先核对本机备份和同步方向，修复经 main 发布。公共仓库只保留通用规则。
