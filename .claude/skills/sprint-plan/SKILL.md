---
name: sprint-plan
description: "根据当前里程碑、已完成工作和可用产能，生成新的冲刺计划或更新现有计划。会从生产文档和设计待办中提取上下文。"
argument-hint: "[new|update|status] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit
context: |
  !ls production/sprints/ 2>/dev/null
---

## 阶段 0：解析参数

提取模式参数（`new`、`update` 或 `status`）以及任何 `--review [full|lean|solo]`
标志。将 review 模式存为本次运行的覆盖值（见 `.claude/docs/director-gates.md`）。

---

## 阶段 1：收集上下文

1. **从 `production/milestones/` 读取当前里程碑。**

2. **从 `production/sprints/` 读取上一个冲刺**（如果有），以
   了解速度和延续项。

3. **扫描 `design/gdd/` 中标记为可实施的功能相关设计文档。**

4. **检查 `production/risk-register/` 中的风险登记表。**

---

## 阶段 2：生成输出

对于 `new`：

**生成一份冲刺计划**，遵循以下格式并展示给用户。询问："我可以将这份冲刺计划写入 `production/sprints/sprint-[N].md` 吗？" 如果可以，则写入文件，必要时创建目录。Verdict: **COMPLETE** — 已创建冲刺计划。如果不可以：Verdict: **BLOCKED** — 用户拒绝写入。

```markdown
# 冲刺 [N] -- [Start Date] 到 [End Date]

## 冲刺目标
[一句话描述本次冲刺对里程碑的推进成果]

## 产能
- 总天数: [X]
- 缓冲（20%）: [Y 天，预留给未计划工作]
- 可用: [Z 天]

## 任务

### 必做（关键路径）
| ID | 任务 | 代理/负责人 | 预估天数 | 依赖项 | 验收标准 |
|----|------|-------------|-----------|--------|---------|

### 应做
| ID | 任务 | 代理/负责人 | 预估天数 | 依赖项 | 验收标准 |
|----|------|-------------|-----------|--------|---------|

### 可选
| ID | 任务 | 代理/负责人 | 预估天数 | 依赖项 | 验收标准 |
|----|------|-------------|-----------|--------|---------|

## 上一冲刺延续项
| 任务 | 原因 | 新预估 |
|------|------|-------|

## 风险
| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|----------|

## 对外部因素的依赖
- [列出任何外部依赖]

## 本次冲刺的完成定义
- [ ] 所有必做任务完成
- [ ] 所有任务通过验收标准
- [ ] 交付功能中没有 S1 或 S2 级 bug
- [ ] 如有偏差，设计文档已更新
- [ ] 代码已审查并合并
```

对于 `status`：

**生成状态报告**：

```markdown
# 冲刺 [N] 状态 -- [Date]

## 进度: [X/Y 个任务完成] ([Z%])

### 已完成
| 任务 | 完成者 | 备注 |
|------|--------|------|

### 进行中
| 任务 | 负责人 | 完成度 | 阻塞项 |
|------|--------|--------|--------|

### 未开始
| 任务 | 负责人 | 有风险？ | 备注 |
|------|--------|----------|------|

### 已阻塞
| 任务 | 阻塞原因 | 阻塞项负责人 | ETA |
|------|----------|--------------|-----|

## 燃尽评估
[正常 / 落后 / 超前]
[如果落后：说明要削减或延期哪些内容]

## 新出现的风险
- [本次冲刺中识别出的任何新风险]
```

---

## 阶段 3：写入冲刺状态文件

在生成新的冲刺计划后，也写入 `production/sprint-status.yaml`。
这是故事状态的机器可读事实来源，由
`/sprint-status`、`/story-done` 和 `/help` 读取时无需 markdown 解析。

询问："我也可以写入 `production/sprint-status.yaml` 来跟踪故事状态吗？"

格式：

```yaml
# 由 /sprint-plan 自动生成。由 /story-done 更新。
# 请勿手动编辑——使用 /story-done 更新故事状态。

sprint: [N]
goal: "[sprint goal]"
start: "[YYYY-MM-DD]"
end: "[YYYY-MM-DD]"
generated: "[YYYY-MM-DD]"
updated: "[YYYY-MM-DD]"

stories:
  - id: "[epic-story, e.g. 1-1]"
    name: "[story name]"
    file: "[production/stories/path.md]"
    priority: must-have        # must-have | should-have | nice-to-have
    status: ready-for-dev      # backlog | ready-for-dev | in-progress | review | done | blocked
    owner: ""
    estimate_days: 0
    blocker: ""
    completed: ""
```

从冲刺计划的任务表初始化每个故事：
- 必做任务 → `priority: must-have`，`status: ready-for-dev`
- 应做任务 → `priority: should-have`，`status: backlog`
- 可选任务 → `priority: nice-to-have`，`status: backlog`

对于 `update`：读取现有的 `sprint-status.yaml`，为
未变更的故事沿用状态，添加新故事，移除已删除故事。

---

## 阶段 4：制片可行性阶段门检查

在最终确定冲刺计划之前，通过 Task 使用阶段门 **PR-SPRINT**（`.claude/docs/director-gates.md`）spawn `producer`。

传入：拟议的故事列表（标题、预估、依赖项）、团队总产能（小时/天）、上一冲刺的任何延续项、里程碑约束和截止日期。

呈现 producer 的评估。如果为 UNREALISTIC，则在请求写入批准之前修订故事选择（将故事延期到 Should Have 或 Nice to Have）。如果为 CONCERNS，则将其提出并让用户决定是否调整。

在处理完 producer 的 verdict 后，添加：

> **范围检查：**如果本次冲刺包含超出原始 epic 范围新增的故事，在实施开始前运行 `/scope-check [epic]` 以检测范围蔓延。

---

## 阶段 5：后续步骤

在冲刺计划写入后，建议：

- `/sprint-status` — 在冲刺中期检查进度
- `/scope-check [epic]` — 在实施开始前验证没有范围蔓延
- `/dev-story [story-file]` — 开始实现第一个故事
- `/story-readiness [story-file]` — 在开始前验证故事已准备就绪