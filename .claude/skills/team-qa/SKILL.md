---
name: team-qa
description: "协调 QA 团队完成完整的测试周期。协调 qa-lead（策略 + 测试计划）和 qa-tester（测试用例编写 + 缺陷报告）为冲刺或功能生成完整的 QA 包。涵盖：测试计划生成、测试用例编写、冒烟测试门禁、手动 QA 执行和签核报告。"
argument-hint: "[sprint | feature: system-name]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Task, AskUserQuestion
agent: qa-lead
---

当此技能被调用时，通过结构化的测试周期协调 QA 团队。

**决策点：** 在每个阶段转换时，使用 `AskUserQuestion` 将子代理的提案作为可选选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签捕获决策。用户必须批准后才能进入下一阶段。

## Team Composition 团队组成

- **qa-lead** — QA 策略、测试计划生成、故事分类、签核报告
- **qa-tester** — 测试用例编写、缺陷报告编写、手动 QA 文档

## How to Delegate 如何委派

使用 Task 工具将每个团队成员作为子代理生成：
- `subagent_type: qa-lead` — 策略、规划、分类、签核
- `subagent_type: qa-tester` — 测试用例编写和缺陷报告编写

始终在每个代理的提示中提供完整上下文（故事文件路径、QA 计划路径、范围约束）。在可能的情况下并行启动独立的 qa-tester 任务（例如，第 5 阶段中的多个故事可以同时搭建脚手架）。

## Pipeline 流程

### Phase 1: Load Context 加载上下文

在执行任何操作之前，收集完整范围：

1. 从参数中检测当前冲刺或功能范围：
   - 如果参数是冲刺标识符（例如 `sprint-03`）：读取 `production/sprints/[sprint]/` 中的所有故事文件
   - 如果参数是 `feature: [system-name]`：glob 标记为该系统的故事文件
   - 如果没有参数：读取 `production/session-state/active.md` 和 `production/sprint-status.yaml`（如果存在）以推断活动冲刺

2. 读取 `production/stage.txt` 以确认当前项目阶段。

3. 统计找到的故事数量并向用户报告：
   > "QA 周期开始于 [sprint/feature]。找到 [N] 个故事。当前阶段：[stage]。准备开始 QA 策略？"

### Phase 2: QA Strategy QA 策略 (qa-lead)

通过 Task 生成 `qa-lead` 以审查所有范围内的故事并制定 QA 策略。

提示 qa-lead：
- 读取每个故事文件
- 按类型对每个故事进行分类：**Logic 逻辑** / **Integration 集成** / **Visual/Feel 视觉/手感** / **UI 界面** / **Config/Data 配置/数据**
- 识别哪些故事需要自动化测试证据与手动 QA
- 标记任何缺少验收标准或缺少测试证据的故事，这些会阻塞 QA
- 估算手动 QA 工作量（所需测试会话数量）
- 检查 `tests/smoke/` 中的冒烟测试场景；对于每个场景，评估是否可以在当前构建中验证。生成冒烟检查结论：**PASS 通过** / **PASS WITH WARNINGS 通过但有警告 [列表]** / **FAIL 失败 [失败列表]**
- 生成策略摘要表和冒烟检查结果：

  | Story 故事 | Type 类型 | Automated Required 需要自动化 | Manual Required 需要手动 | Blocker? 阻塞？ |
  |-------|------|--------------------|-----------------|----------|

  **Smoke Check 冒烟检查**: [PASS / PASS WITH WARNINGS / FAIL] — [如果不是 PASS 则提供详情]

如果冒烟检查结果是 **FAIL**，qa-lead 必须显著列出失败项。在冒烟检查失败的情况下，QA 无法通过策略阶段。

向用户呈现 qa-lead 的完整策略，然后使用 `AskUserQuestion`：

```
question: "QA 策略审查"
options:
  - "看起来不错 — 继续测试计划"
  - "在继续之前调整故事类型"
  - "跳过被阻塞的故事并继续其余部分"
  - "冒烟检查失败 — 修复问题并重新运行 /team-qa"
  - "取消 — 首先解决阻塞项"
```

如果冒烟检查 **FAIL**：不要继续到第 3 阶段。显示失败项并停止。用户必须修复它们并重新运行 `/team-qa`。
如果冒烟检查 **PASS WITH WARNINGS**：在签核报告中记录警告并继续。
如果存在阻塞项：明确列出它们。用户可以选择跳过被阻塞的故事或取消周期。

### Phase 3: Test Plan Generation 测试计划生成

使用第 2 阶段的策略，生成结构化的测试计划文档。

测试计划应涵盖：
- **Scope 范围**：冲刺/功能名称、故事数量、日期
- **Story Classification Table 故事分类表**：来自第 2 阶段策略
- **Automated Test Requirements 自动化测试要求**：哪些故事需要测试文件，`tests/` 中的预期路径
- **Manual QA Scope 手动 QA 范围**：哪些故事需要手动演练以及要验证什么
- **Out of Scope 超出范围**：本周期明确不测试的内容及原因
- **Entry Criteria 进入标准**：QA 开始前必须满足的条件（冒烟检查通过、构建稳定）
- **Exit Criteria 退出标准**：什么构成完成的 QA 周期（所有故事 PASS 或 FAIL 并提交缺陷）

询问："我可以将 QA 计划写入 `production/qa/qa-plan-[sprint]-[date].md` 吗？"

仅在获得批准后写入。

### Phase 4: Test Case Writing 测试用例编写 (qa-tester)

> **冒烟检查**作为第 2 阶段（QA 策略）的一部分执行。如果第 2 阶段的冒烟检查返回 FAIL，周期在那里停止。此阶段仅在第 2 阶段冒烟检查为 PASS 或 PASS WITH WARNINGS 时运行。

对于每个需要手动 QA 的故事（视觉/手感、UI、没有自动化测试的集成）：

为每个故事通过 Task 生成 `qa-tester`（尽可能并行运行），提供：
- 故事文件路径
- 该故事的 QA 计划相关部分
- 正在测试的系统的 GDD 验收标准（如果可用）
- 编写涵盖所有验收标准的详细测试用例的说明

每个测试用例集应包括：
- **Preconditions 前置条件**：测试开始前所需的游戏状态
- **Steps 步骤**：编号的、明确的操作
- **Expected Result 预期结果**：应该发生什么
- **Actual Result 实际结果**：留空供测试人员填写
- **Pass/Fail 通过/失败**：留空字段

在执行前向用户呈现测试用例以供审查。按故事分组。

每个故事组使用 `AskUserQuestion`（一次批处理 3-4 个）：

```
question: "[故事组] 的测试用例已准备好。在手动 QA 开始前审查？"
options:
  - "已批准 — 开始这些故事的手动 QA"
  - "修订 [story name] 的测试用例"
  - "跳过 [story name] 的手动 QA — 尚未准备好"
```

### Phase 6: Manual QA Execution 手动 QA 执行

逐个完成已批准的手动 QA 列表中的每个故事。

将故事分批为 3-4 个一组，并对每组使用 `AskUserQuestion`：

```
question: "手动 QA — [故事标题]\n[要测试内容的简要描述]"
options:
  - "PASS — 所有验收标准已验证"
  - "PASS WITH NOTES — 发现轻微问题（之后描述）"
  - "FAIL — 标准未满足（之后描述）"
  - "BLOCKED — 尚无法测试（原因）"
```

在每个 FAIL 结果后：使用 `AskUserQuestion` 收集失败描述，然后通过 Task 生成 `qa-tester` 在 `production/qa/bugs/` 中编写正式的缺陷报告。

缺陷报告命名：`BUG-[NNN]-[short-slug].md`（从目录中现有缺陷递增 NNN）。

收集所有结果后，总结：
- 故事 PASS：[数量]
- 故事 PASS WITH NOTES：[数量]
- 故事 FAIL：[数量] — 已提交缺陷：[ID]
- 故事 BLOCKED：[数量]

### Phase 7: QA Sign-Off Report QA 签核报告

通过 Task 生成 `qa-lead` 以使用第 4-6 阶段的所有结果生成签核报告。

签核报告格式：

```markdown
## QA Sign-Off Report: [Sprint/Feature]
## QA 签核报告：[Sprint/Feature]
**Date 日期**: [date]
**QA Lead sign-off QA 负责人签核**: [pending 待定]

### Test Coverage Summary 测试覆盖率摘要
| Story 故事 | Type 类型 | Auto Test 自动测试 | Manual QA 手动 QA | Result 结果 |
|-------|------|-----------|-----------|--------|
| [title] | Logic | PASS | — | PASS |
| [title] | Visual | — | PASS | PASS |

### Bugs Found 发现的缺陷
| ID | Story 故事 | Severity 严重性 | Status 状态 |
|----|-------|----------|--------|
| BUG-001 | [story] | S2 | Open |

### Verdict 结论: APPROVED 批准 / APPROVED WITH CONDITIONS 有条件批准 / NOT APPROVED 未批准

**Conditions 条件**（如果有）：[列出构建推进前必须修复的内容]

### Next Step 下一步
[基于结论的指导]
```

结论规则：
- **APPROVED 批准**：所有故事 PASS 或 PASS WITH NOTES；没有未解决的 S1/S2 缺陷
- **APPROVED WITH CONDITIONS 有条件批准**：有未解决的 S3/S4 缺陷，或记录了 PASS WITH NOTES 问题；没有 S1/S2 缺陷
- **NOT APPROVED 未批准**：有任何未解决的 S1/S2 缺陷；或故事 FAIL 且没有记录的变通方法

按结论的下一步指导：
- APPROVED："构建已准备好进入下一阶段。运行 `/gate-check` 以验证推进。"
- APPROVED WITH CONDITIONS："在推进前解决条件。S3/S4 缺陷可以推迟到打磨阶段。"
- NOT APPROVED："在推进前解决 S1/S2 缺陷并重新运行 `/team-qa` 或针对性的手动 QA。"

询问："我可以将此 QA 签核报告写入 `production/qa/qa-signoff-[sprint]-[date].md` 吗？"

仅在获得批准后写入。

## Error Recovery Protocol 错误恢复协议

如果任何生成的代理（通过 Task）返回 BLOCKED、错误或无法完成：

1. **立即显示**：在继续依赖阶段之前向用户报告"[AgentName]：BLOCKED — [原因]"
2. **评估依赖关系**：检查被阻塞代理的输出是否被后续阶段所需。如果是，在没有用户输入的情况下不要越过该依赖点。
3. **通过 AskUserQuestion 提供选项**，包括以下选择：
   - 跳过此代理并在最终报告中注明缺口
   - 以更窄的范围重试
   - 在此停止并首先解决阻塞项
4. **始终生成部分报告** — 输出已完成的任何内容。永远不要因为一个代理被阻塞而丢弃工作。

常见阻塞项：
- 输入文件缺失（故事未找到、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实施；首先运行 `/architecture-decision`
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 和故事之间的指令冲突 → 显示冲突，不要猜测

## Output 输出

涵盖以下内容的摘要：范围内的故事、冒烟检查结果、手动 QA 结果、已提交的缺陷（包括 ID 和严重性）以及最终的 APPROVED / APPROVED WITH CONDITIONS / NOT APPROVED 结论。

Verdict 结论：**COMPLETE 完成** — QA 周期已完成。
Verdict 结论：**BLOCKED 阻塞** — 冒烟检查失败或关键阻塞项阻止了周期完成；已生成部分报告。
