---
name: test-evidence-review
description: "测试文件和手动证据文档的质量审查。不仅检查存在性——还评估断言覆盖率、边界情况处理、命名约定和证据完整性。为每个故事生成 ADEQUATE/INCOMPLETE/MISSING 判定。在 QA 签署前或按需运行。"
argument-hint: "[story-path | sprint | system-name]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
---

# Test Evidence Review（测试证据审查）

`/smoke-check` 验证测试文件**存在**且**通过**。本技能更进一步——审查这些测试和证据文档的**质量**。
一个存在且通过的测试文件可能仍然遗漏关键行为的覆盖。
一个存在的手动证据文档可能缺少关闭所需的签署。

**输出：** 摘要报告（在对话中）+ 可选的 `production/qa/evidence-review-[date].md`

**何时运行：**
- 在 QA 交接签署前（`/team-qa` 第 5 阶段）
- 对任何测试质量存疑的故事
- 作为里程碑审查的一部分，用于 Logic 和 Integration 故事质量审计

---

## 1. 解析参数

**模式：**
- `/test-evidence-review [story-path]` — 审查单个故事的证据
- `/test-evidence-review sprint` — 审查当前冲刺中的所有故事
- `/test-evidence-review [system-name]` — 审查某个史诗/系统中的所有故事
- 无参数 — 询问范围："单个故事"、"当前冲刺"、"某个系统"

---

## 2. 加载范围内的故事

根据参数：

**单个故事**：直接读取故事文件。提取：故事类型、Test Evidence 部分、故事 slug、系统名称。

**冲刺**：读取 `production/sprints/` 中最近修改的文件。
从冲刺计划中提取故事文件路径列表。读取每个故事文件。

**系统**：Glob `production/epics/[system-name]/story-*.md`。读取每个。

对于每个故事，收集：
- `Type:` 字段（Logic / Integration / Visual/Feel / UI / Config/Data）
- `## Test Evidence` 部分 — 声明的预期测试文件路径或证据文档
- 故事 slug（从文件名）
- 系统名称（从目录路径）
- 验收标准列表（所有复选框项）

---

## 3. 定位证据文件

对于每个故事，查找证据：

**Logic 故事**：Glob `tests/unit/[system]/[story-slug]_test.*`
  - 如果未找到，还尝试：在 `tests/unit/[system]/` 中 Grep 包含故事 slug 的文件

**Integration 故事**：Glob `tests/integration/[system]/[story-slug]_test.*`
  - 还检查 `production/session-logs/` 中提到该故事的游戏测试记录

**Visual/Feel 和 UI 故事**：Glob `production/qa/evidence/[story-slug]-evidence.*`

**Config/Data 故事**：Glob `production/qa/smoke-*.md`（任何冒烟检查报告）

记录每个故事找到的内容（路径）或未找到的内容（缺口）。

---

## 4. 审查自动化测试质量（Logic / Integration）

对于找到的每个测试文件，读取并评估：

### 断言覆盖率

计算不同断言的数量（包含 assert、expect、check、verify 或引擎特定断言模式的行）。低断言计数是质量信号——每个测试函数只做 1 个断言的测试可能无法覆盖预期行为的范围。

阈值：
- **每个测试函数 3+ 个断言** → 正常
- **每个测试函数 1-2 个断言** → 标记为可能较薄
- **0 个断言**（测试存在但无断言）→ 标记为 BLOCKING — 测试空洞通过，不证明任何事情

### 边界情况覆盖

对于故事中包含数字、阈值或"当 X 发生时"条件的每个验收标准：检查测试函数名称或测试主体是否引用该特定情况。

启发式方法：
- 在测试文件中 Grep "zero"、"max"、"null"、"empty"、"min"、"invalid"、"boundary"、"edge" — 存在任何一个都是积极信号
- 如果故事有带特定边界的 Formulas 部分：检查测试是否在最小/最大值处执行

### 命名质量

测试函数名称应描述：场景 + 预期结果。
模式：`test_[scenario]_[expected_outcome]`

标记通用命名的函数（`test_1`、`test_run`、`testBasic`）为**命名问题** — 它们使故障更难诊断。

### 公式可追溯性

对于 GDD 有 Formulas 部分的 Logic 故事：检查测试文件是否包含至少一个测试，其名称或注释引用公式名称或公式值。执行公式但不按名称提及的测试在公式更改时更难维护。

---

## 5. 审查手动证据质量（Visual/Feel / UI）

对于找到的每个证据文档，读取并评估：

### 标准关联

证据文档应引用故事中的每个验收标准。
检查：证据文档是否包含每个标准（或清晰的改述）？
缺少标准意味着某个标准从未被验证。

### 签署完整性

检查三个签署行（或等效字段）：
- 开发者签署
- 设计师/美术主管签署（对于 Visual/Feel）
- QA 主管签署

如果任何缺失或空白：标记为 INCOMPLETE — 没有所有必需的签署，故事无法完全关闭。

### 截图/工件完整性

对于 Visual/Feel 故事：检查证据文档中是否引用了截图文件路径。如果引用，Glob 它们以确认存在。

对于 UI 故事：检查是否存在演练序列（逐步交互日志）。

### 日期覆盖

证据文档应有日期。如果日期早于故事的最后重大更改（启发式：与冲刺计划中的冲刺开始日期比较），标记为 POTENTIALLY STALE — 证据可能未覆盖最终实现。

---

## 6. 构建审查报告

对于每个故事，分配判定：

| 判定 | 含义 |
|---------|---------|
| **ADEQUATE** | 测试/证据存在，通过质量检查，所有标准已覆盖 |
| **INCOMPLETE** | 测试/证据存在但有质量缺口（断言薄弱、缺少签署） |
| **MISSING** | 需要测试或证据的故事类型未找到 |

整体冲刺/系统判定是存在的最差故事判定。

```markdown
## Test Evidence Review（测试证据审查）

> **Date**: [date]
> **Scope**: [single story path | Sprint [N] | [system name]]
> **Stories reviewed**: [N]
> **Overall verdict**: ADEQUATE / INCOMPLETE / MISSING

---

### Story-by-Story Results（逐个故事结果）

#### [Story Title] — [Type] — [ADEQUATE/INCOMPLETE/MISSING]

**Test/evidence path**: `[path]` (found) / (not found)

**Automated test quality** *(Logic/Integration only)*:
- Assertion coverage: [N per function on average] — [adequate / thin / none]
- Edge cases: [covered / partial / not found]
- Naming: [consistent / [N] generic names flagged]
- Formula traceability: [yes / no — formula names not referenced in tests]

**Manual evidence quality** *(Visual/Feel/UI only)*:
- Criterion linkage: [N/M criteria referenced]
- Sign-offs: [Developer ✓ | Designer ✗ | QA Lead ✗]
- Artefacts: [screenshots present / missing / N/A]
- Freshness: [dated [date] — current / potentially stale]

**Issues**:
- BLOCKING: [description] *(prevents story-done)*
- ADVISORY: [description] *(should fix before release)*

---

### Summary（摘要）

| Story | Type | Verdict | Issues |
|-------|------|---------|--------|
| [title] | Logic | ADEQUATE | None |
| [title] | Integration | INCOMPLETE | Thin assertions (avg 1.2/function) |
| [title] | Visual/Feel | INCOMPLETE | QA lead sign-off missing |
| [title] | Logic | MISSING | No test file found |

**BLOCKING items** (must resolve before story can be closed): [N]
**ADVISORY items** (should address before release): [N]
```

---

## 7. 写入输出（可选）

在对话中呈现报告。

询问："我可以将此测试证据审查写入 `production/qa/evidence-review-[date].md` 吗？"

这是可选的——报告本身就很有用。仅在用户需要持久记录时写入。

报告后：

- 对于 BLOCKING 项："这些必须在 `/story-done` 标记故事为 Complete 之前解决。您现在想处理其中任何一个吗？"
- 对于薄弱断言："考虑运行 `/test-helpers [system]` 查看常见情况的脚手架断言模式。"
- 对于缺少的签署："需要 [role] 的手动签署。与他们分享 `[evidence-path]` 以完成签署。"

判定：**COMPLETE** — 证据审查完成。如果发现 BLOCKING 项，使用 CONCERNS。

---

## Collaborative Protocol（协作协议）

- **报告质量问题，不修复它们** — 本技能读取和评估；不修改测试文件或证据文档
- **ADEQUATE 意味着足以发布，而非完美** — 避免对功能正常且足够全面以提供信心的测试吹毛求疵
- **BLOCKING 与 ADVISORY 的区别很重要** — 仅在缺口使故事标准真正未验证时标记 BLOCKING
- **写入前询问** — 报告文件是可选的；始终在写入前确认
