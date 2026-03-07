# Projects

> 维护规则（2026-03-07 起生效）
- 本文件采用“更新模式（覆盖式快照）”，每个项目仅保留：最新进展、当前状态、硬性要求。
- 过程性增量记录不在此累积，统一写入项目内 `docs/00_management/05-scope-change-log.md`。
- 当项目状态变化时，直接更新对应项目块内容，不追加长流水。

## ai-global-news（全球 AI 资讯项目）

### 最新进展
- 项目根目录已统一为：`~/.openclaw/project/ai-global-news/`。
- 方案与代码已完成主要链路（后端采集/清洗/入库/API、前端页面、日志与文档体系）。
- 已建立 supervisor/executor 双任务方案并做过多轮修正；当前按用户要求处于暂停复核状态。

### 当前状态
- 文档与实现基础完善，进入“生产就绪补证据”阶段。
- 关键缺口聚焦：持续稳定性证据、上线门禁指标、监控告警闭环。

### 硬性要求
- 严格在 `~/.openclaw/project/ai-global-news/` 内执行项目 git 操作。
- executor 若有有效改动必须 `commit + push`，无改动要明确报告。
- 异常/范围变更同时记录到项目 `05-scope-change-log.md` 与本仓库记忆体系。
- 技术栈偏好：本地开发优先 SQLite3。

## IdleWoool（Web 挂机游戏项目）

### 最新进展
- 项目目录：`~/.openclaw/project/IdleWoool/`。
- 文档已分层：
  - 管理：`docs/00_management/`
  - 游戏开发：`docs/10_game_design/`
- 已落地持续执行评审机制（评审清单/日志/决策台账/待拍板池）。
- 执行者任务：`idlewoool-doc-executor-10min`（jobId: `17afb69f-392b-4d6b-9d40-09d8ea4f7ec1`）。

### 当前状态
- 文档工程持续推进中；评审闭环机制已可用。
- 定时任务当前状态：`paused`（`enabled=false`）。

### 硬性要求
- 源资料目录 ` /Users/jarod-macmini/SeaFile/Seafile/GameDesign/02_IdleWoool ` 仅可读取，不可写入/移动/删除。
- 执行者输出频道固定为：`1478835503024574545`。
- `memory/projects.md` 仅保留最新快照；增量过程记录写入 `docs/00_management/05-scope-change-log.md`。
