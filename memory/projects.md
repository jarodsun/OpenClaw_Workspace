# Projects

## ai-global-news（全球AI资讯项目）

### 2026-03-07 00:00 (Asia/Shanghai)
- 已核验文件：`docs/03-execution-plan.md`。
- 已核验目录：`~/.openclaw/project/ai-global-news/`。
- 真实现状：
  - 文档：`docs/01~06` 已存在（含部署回滚 runbook）。
  - 后端：FastAPI 主程序、配置、日志、健康检查、SQLite+Alembic 迁移、采集器（RSS/API/WEB）、调度、清洗、去重、分类、摘要、核心 API 与测试已落地。
  - 前端：资讯流、详情页、标签页、管理页已落地。
  - 验收/上线缺口：暂无实测验收指标结果（成功率/摘要率/重复率/P95/72h 稳定性）、压测与监控告警未见已完成证据。

### 里程碑状态（按执行计划）
- Phase 0：已完成
- Phase 1：已完成
- Phase 2：已完成
- Phase 3：已完成
- Phase 4：已完成
- Phase 5：进行中（仅“部署与回滚预案”已完成）

### 上线结论
- 不可上线

## IdleWoool（Web 挂机游戏项目）

### 2026-03-07 03:16 (Asia/Shanghai)
- 已创建项目目录：`~/.openclaw/project/IdleWoool/`。
- 已建立文档体系与索引：`docs/00-docs-index.md`。
- 已导入参考资料：`docs/README.from_02_IdleWoool.md`（需求）与 `data/reference/woool_data/`（数值表）。
- 已补充执行治理文档：
  - `docs/03-execution-plan.md`
  - `docs/05-scope-change-log.md`

### 当前状态
- 已完成：文档框架、参考资料入库、执行与范围管理机制、PRD v1.0（`docs/01-product-requirements.md`）。
- 进行中：核心文档内容完善（核心循环/MVP/数值与API契约）。
- 未开始：前端 Next.js 与后端 FastAPI 的实装开发。

### 2026-03-07 03:20 (Asia/Shanghai)
- 本轮完成：补全 `docs/01-product-requirements.md`，覆盖产品定位、目标用户、核心循环、MVP 边界、指标与风险。
- 同步更新：`docs/03-execution-plan.md` 勾选 `01-product-requirements.md`；`docs/05-scope-change-log.md` 追加变更记录。
- 下一焦点：`docs/02-game-design-core-loop.md`（把 PRD 目标映射为可执行玩法循环与数值入口）。

### 2026-03-07 03:28 (Asia/Shanghai)
- IdleWoool 文档结构已分层：
  - 进度管理文档迁移到 `docs/00_management/`（执行计划、范围变更）
  - 游戏开发文档迁移到 `docs/10_game_design/`
- 文档索引 `docs/00-docs-index.md` 已按新结构更新。
- IdleWoool 执行者任务已同步更新：
  - 读取/更新路径改为 `docs/00_management/*`
  - 输出频道改为 `1478835503024574545`

### 2026-03-07 03:57 (Asia/Shanghai)
- IdleWoool 已落地“持续执行 + 评审闭环 + 待拍板问题池”机制：
  - 新增管理文档：`06-review-checklist.md`、`07-review-log.md`、`08-decision-register.md`、`09-open-questions.md`
  - 文档索引已同步更新。
- 执行者任务提示词已升级为：不停机持续推进、自动修正非关键问题、关键问题沉淀到 `09-open-questions.md`。
- 执行者输出频道保持：`1478835503024574545`；任务当前仍为暂停状态（`enabled=false`）。

### 2026-03-07 04:08 (Asia/Shanghai)
- 已按用户要求将 `docs/00_management/03-execution-plan.md` 从“按周”改为“按阶段（D1~D5）”细化。
- 已将 `01-product-requirements.md` 在执行计划中的状态明确为未完成（`[ ]`）。
- 已更新 `docs/00_management/05-scope-change-log.md`，记录：
  - PRD 完成状态回退原因与影响
  - 执行计划阶段化细化与路径统一
