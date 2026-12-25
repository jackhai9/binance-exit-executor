# binance-exit-executor 项目 Skills 说明

本目录存放 **binance-exit-executor 仓库特有** 的 Agent Skills（`.agents/skills/` 为唯一权威源；Claude Code 通过 `.claude/skills/<name>` 单 skill 软链共享同一份 `SKILL.md`）。

## 一、本仓特有 Skills

| Skill | 作用 | 什么时候调用 |
| :--- | :--- | :--- |
| [`verify`](./verify/SKILL.md) | 端到端验收清单：运行 `uv run pyright src/`、`uv run pytest -q`、按改动模块跑执行/交易所/风控止损/WS 专项测试，并检查 `git diff --check` 与无密钥/日志残留。 | 每次改完代码、准备提交或提 PR 前调用。 |
| [`binance-exit-executor-review`](./binance-exit-executor-review/SKILL.md) | 聚焦交易退出执行安全、保护止损边界与文档漂移的只读审查清单。 | 需要对改动做独立只读 code review 时调用。 |
| [`binance-exit-executor-release`](./binance-exit-executor-release/SKILL.md) | 发版与交付流程：校验类型、测试、文档同步与 `docs/release.md` 门禁。 | 准备提交发版或打 tag 时调用。 |

## 二、搭配全局 Skills 使用（速查对照）

| Skill | 作用域 | 核心解决什么问题 | 什么时候调用 |
| :--- | :--- | :--- | :--- |
| **`/verify`** | 本仓特有 | 改完有没有改坏（类型、测试、风控门禁）？ | 每次提交 / PR 前 |
| **`/weekly-audit`** | 全局通用 | 哪里有 flaky 测试、静态/文档漂移或过期分支？ | 每周或阶段收尾（先出只读体检单） |
| **`/optimize`** | 全局通用 | 哪里跑得慢、占资源多？（无参数先摸底排行，带目标跑实测优化闭环并调 `/verify`） | 想要提速或降耗优化时 |
| **`/handoff`** | 全局通用 | 长会话交接与上下文归档 | 需要换新会话继续任务时 |
