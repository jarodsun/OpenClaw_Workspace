# MEMORY.md - Long-term memory

## 存储规范
- 本项目的非结构化记忆存储在 `memory/` 目录下。
- 检索优先级：优先查阅专用文件，最后查阅每日日志。
- `memory/projects.md` 采用“覆盖式项目快照”维护：每个项目仅保留最新进展/当前状态/硬性要求。
- 项目执行过程的增量变更统一记录在对应项目 `docs/00_management/05-scope-change-log.md`。

## 目录索引
- **项目实战**：[[memory/projects.md]] - 记录当前 OpenClaw 开发进度。
- **环境配置**：[[memory/infra.md]] - 包含截图目录中的部署环境信息。
- **经验总结**：[[memory/lessons.md]] - 记录遇到的 bug 及修复方案。
- **原始记录**：[[memory/2026-03-03.md]] - 今天的详细对话决策。

## 关联说明
- 个人偏好参考根目录的 [[USER.md]]。
- 工具定义参考根目录的 [[TOOLS.md]]。
- 每日日志格式：`memory/YYYY-MM-DD.md`（AGENTS.md 要求的格式）。

## 🔄 与 AGENTS.md 的协作逻辑
- **主会话**：先读 `memory/YYYY-MM-DD.md`（今天+昨天）→ 再读 `MEMORY.md`
- **专用文件**：`memory/projects.md`, `memory/infra.md`, `memory/lessons.md` 优先查阅
- **目录**：统一使用 `memory/`（无前导斜杠），与 AGENTS.md 保持一致

## Project 目录说明

- `~/.openclaw/project` 设定为所有项目的根目录
- 每个项目需在该目录下创建独立文件夹
- 根目录的 `README.md` 应包含项目规范说明