# Self-Improving-Agent 配置与使用说明（OpenClaw）

更新时间：2026-03-07

## 一、已完成配置

基于 `https://clawhub.ai/pskoett/self-improving-agent` 的说明，当前环境已完成以下配置：

1. Skill 目录已就绪
- `skills/self-improving-agent/`
- 包含 `SKILL.md`、`scripts/`、`hooks/`、`references/`、`assets/`、`.learnings/`

2. 学习日志目录已初始化（workspace 级）
- `/.learnings/LEARNINGS.md`
- `/.learnings/ERRORS.md`
- `/.learnings/FEATURE_REQUESTS.md`

3. 脚本执行权限已设置
- `skills/self-improving-agent/scripts/activator.sh`
- `skills/self-improving-agent/scripts/error-detector.sh`
- `skills/self-improving-agent/scripts/extract-skill.sh`

4. Hook 已部署并启用（OpenClaw）
- Hook 目录：`~/.openclaw/hooks/self-improvement/`
- 执行结果：`openclaw hooks enable self-improvement` 成功
- 说明：此操作会更新 `~/.openclaw/openclaw.json`（OpenClaw 自动写入）

## 二、这套 Skill 是做什么的

这是“持续改进日志”机制，不是业务功能插件。

它用于把日常工作中的以下信息结构化沉淀：
- 错误（命令失败、工具异常、接口失败）
- 纠正（用户指出理解错误）
- 能力缺口（用户提出当前不具备的能力）
- 最佳实践（更优解法、可复用流程）

## 三、日常使用规则（建议）

### 1) 记录到哪里
- 命令/工具失败 → `/.learnings/ERRORS.md`
- 用户纠正你 → `/.learnings/LEARNINGS.md`
- 新能力需求 → `/.learnings/FEATURE_REQUESTS.md`

### 2) 记录字段（最小集）
每条记录至少包含：
- 唯一 ID（如 `ERR-20260307-001`）
- 时间
- 优先级
- 状态（`pending` / `resolved` / `in_progress`）
- 摘要
- 上下文
- 建议动作

### 3) 状态闭环
问题解决后，把状态从 `pending` 改为 `resolved`，并补 `Resolution`（时间/提交号/说明）。

### 4) 提升为长期规范
高价值经验应提升到：
- 工作流类 → `AGENTS.md`
- 工具坑点类 → `TOOLS.md`
- 行为习惯类 → `SOUL.md`
- 项目级长期记忆 → `MEMORY.md` 或 `memory/projects.md`

## 四、推荐工作流（与你当前流程兼容）

你现在已有：
- 项目内阶段计划与变更日志（如 `docs/00_management/03/05`）
- 评审闭环（如 `06/07/08/09`）

建议补上这一层：
- 技术失败、理解偏差、能力缺口都先落到 `/.learnings/`
- 再从 `/.learnings/` 提炼到项目管理文档/长期记忆

这样可以形成：
- 执行留痕（项目文档）
- 经验留痕（.learnings）
- 长期规范（AGENTS/TOOLS/SOUL/MEMORY）

## 五、常用检查命令

```bash
# 查看 .learnings 文件
ls -la ~/.openclaw/workspace/.learnings

# 查看 hook 状态
openclaw hooks list

# 查看已启用的 self-improvement hook
openclaw hooks list | rg self-improvement
```

## 六、注意事项

1. `self-improving-agent` 的文档里有 `clawdhub` 拼写，实际命令应为 `clawhub`。
2. Hook 是增强项，不是必须；关闭 hook 后手工记录也可工作。
3. `.learnings` 内容建议避免敏感凭据（token/cookie/密钥）。
