---
name: architecture-review
description: "验证项目架构相对于所有 GDD 的完整性与一致性。构建可追踪性矩阵，将每条 GDD 技术需求映射到 ADR，识别覆盖缺口，检测跨 ADR 冲突，验证所有决策中的引擎兼容性一致性，并给出 PASS/CONCERNS/FAIL 结论。这相当于架构领域的 /design-review。"
argument-hint: "[focus: full | coverage | consistency | engine | single-gdd path/to/gdd.md]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Task, AskUserQuestion
agent: technical-director
model: opus
---

# 架构评审

架构评审用于验证完整的架构决策集合是否覆盖了所有游戏设计需求、内部是否一致，以及是否正确针对了项目锁定的引擎版本。它是技术准备（Technical Setup）与前期预制作（Pre-Production）之间的质量门。

**参数模式：**
- **无参数 / `full`**：完整评审——所有阶段
- **`coverage`**：仅做可追踪性——哪些 GDD 需求没有 ADR
- **`consistency`**：仅做跨 ADR 冲突检测
- **`engine`**：仅做引擎兼容性审计
- **`single-gdd [path]`**：评审某一个特定 GDD 的架构覆盖情况
- **`rtm`**：需求可追踪性矩阵（Requirements Traceability Matrix）——在标准矩阵基础上
  扩展包含故事文件路径和测试文件路径；输出
  `docs/architecture/requirements-traceability.md`，其中包含完整的
  GDD 需求 → ADR → Story → Test 链路。用于 Production 阶段，
  当故事和测试已存在时使用。

---

## 阶段 1：加载全部内容

### 阶段 1a — L0：摘要扫描（快速，低 token）

在完整读取任何文档之前，先使用 Grep 提取所有 GDD 和 ADR 中的 `## Summary` 部分：

```
Grep pattern="## Summary" glob="design/gdd/*.md" output_mode="content" -A 4
Grep pattern="## Summary" glob="docs/architecture/adr-*.md" output_mode="content" -A 3
```

对于 `single-gdd [path]` 模式：使用目标 GDD 的摘要识别哪些
ADR 引用了同一系统（对 ADR 按系统名执行 Grep），然后仅完整读取
这些 ADR。完全跳过与之无关的 GDD 的完整读取。

对于 `engine` 模式：只完整读取 ADR——引擎检查不需要 GDD。

对于 `coverage` 或 `full` 模式：继续完整读取以下所有内容。

### 阶段 1b — L1/L2：完整文档加载

读取与当前模式相匹配的所有输入：

### 设计文档
- `design/gdd/` 中所有在评审范围内的 GDD——完整读取每个文件
- `design/gdd/systems-index.md`——系统的权威列表

### 架构文档
- `docs/architecture/` 中所有在评审范围内的 ADR——完整读取每个文件
- 如果存在则读取 `docs/architecture/architecture.md`

### 引擎参考
- `docs/engine-reference/[engine]/VERSION.md`
- `docs/engine-reference/[engine]/breaking-changes.md`
- `docs/engine-reference/[engine]/deprecated-apis.md`
- `docs/engine-reference/[engine]/modules/` 中所有文件

### 项目标准
- `.Codex/docs/technical-preferences.md`

报告一个计数：“已加载 [N] 个 GDD、[M] 个 ADR，引擎：[名称 + 版本]。”

**另外还要读取 `docs/consistency-failures.md`**（如果存在）。提取
Domain 与当前评审系统匹配的条目（Architecture、Engine，或任何正在覆盖的
GDD 域）。将重复出现的模式作为“已知易冲突区域”说明，展示在
阶段 4 冲突检测输出的顶部。

---

## 阶段 2：从每个 GDD 中提取技术需求

### 预加载 TR 注册表

在提取任何需求之前，先读取 `docs/architecture/tr-registry.yaml`
（如果存在）。按 `id` 和规范化后的 `requirement`
文本（小写、去除首尾空白）为现有条目建立索引。这样可以防止多次评审运行中
ID 重新编号。

对于你提取的每条需求，匹配规则如下：
1. 与同一系统中现有注册表条目**完全/近似匹配** →
   复用该条目的 TR-ID，不做修改。仅当 GDD 表述发生变化时，
   才更新注册表中的 `requirement` 文本（意图相同、措辞更清晰）——
   添加一个 `revised: [date]` 字段。
2. **无匹配** → 分配新 ID：该系统下下一个可用的 `TR-[system]-NNN`，
   从现有最高序号 + 1 开始。
3. **存在歧义**（部分匹配、意图不清）→ 询问用户：
   > “`[new requirement text]` 是否与
   > `TR-[system]-NNN: [existing text]` 指的是同一条需求，
   > 还是一条新需求？”
   用户回答：“Same requirement”（复用 ID）或 “New requirement”（新 ID）。

对于注册表中任何带有 `status: deprecated` 的需求——跳过它。
它是被有意从 GDD 中移除的。

对每个 GDD，读取并提取所有**技术需求**——也就是架构为使该系统正常工作
必须提供的内容。技术需求是指任何暗示了特定架构决策的陈述。

需要提取的类别：

| 类别 | 示例 |
|----------|---------|
| **数据结构** | “每个实体都有 health、max health、status effects” → 需要组件/数据模式 |
| **性能约束** | “碰撞检测必须在 200 个实体下以 60fps 运行” → 物理预算 ADR |
| **引擎能力** | “角色动画使用逆向运动学” → IK 系统 ADR |
| **跨系统通信** | “伤害系统同时通知 UI 和音频” → 事件/信号架构 ADR |
| **状态持久化** | “玩家进度在会话之间持久保存” → 存档系统 ADR |
| **线程/时序** | “AI 决策在主线程之外执行” → 并发 ADR |
| **平台需求** | “支持键盘、手柄、触摸” → 输入系统 ADR |

对于每个 GDD，生成一个结构化列表：

```
GDD: [filename]
System: [system name]
Technical Requirements:
  TR-[GDD]-001: [requirement text] → Domain: [Physics/Rendering/etc]
  TR-[GDD]-002: [requirement text] → Domain: [...]
```

这将成为**需求基线**——也就是架构必须覆盖的完整需求集合。

---

## 阶段 3：构建可追踪性矩阵

对于阶段 2 中提取的每条技术需求，搜索 ADR：

1. 读取每个 ADR 的 “GDD Requirements Addressed” 部分
2. 检查它是否显式引用了该需求或其所属 GDD
3. 检查 ADR 的决策文本是否隐式覆盖了该需求
4. 标记覆盖状态：

| 状态 | 含义 |
|--------|---------|
| ✅ **Covered** | 某个 ADR 明确处理了该需求 |
| ⚠️ **Partial** | 某个 ADR 仅部分覆盖，或覆盖情况存在歧义 |
| ❌ **Gap** | 没有任何 ADR 处理该需求 |

构建完整矩阵：

```
## Traceability Matrix

| Requirement ID | GDD | System | Requirement | ADR Coverage | Status |
|---------------|-----|--------|-------------|--------------|--------|
| TR-combat-001 | combat.md | Combat | Hitbox detection < 1 frame | ADR-0003 | ✅ |
| TR-combat-002 | combat.md | Combat | Combo window timing | — | ❌ GAP |
| TR-inventory-001 | inventory.md | Inventory | Persistent item storage | ADR-0005 | ✅ |
```

统计总数：X 个已覆盖，Y 个部分覆盖，Z 个缺口。

---

## 阶段 3b：Story 与 Test 关联（仅 RTM 模式）

*除非参数是 `rtm`，或是存在 story 的 `full` 模式，否则跳过此阶段。*

此阶段在阶段 3 的矩阵基础上扩展，纳入实现每条需求的
story 以及验证它的 test，从而产出完整的
需求可追踪性矩阵（RTM）。

### 步骤 3b-1 — 加载 stories

Glob `production/epics/**/*.md`（排除 EPIC.md 索引文件）。对每个
story 文件：
- 从 story 的 Context 部分提取 `TR-ID`
- 提取 story 文件路径、标题、Status
- 提取 `## Test Evidence` 部分——其中声明的测试文件路径

### 步骤 3b-2 — 加载测试文件

Glob `tests/unit/**/*_test.*` 和 `tests/integration/**/*_test.*`。
建立索引：system → [测试文件路径列表]。

对于步骤 3b-1 中得到的每个测试文件路径，通过 Glob 确认该文件
是否真实存在。如果声明的路径不存在，则标记为 MISSING。

### 步骤 3b-3 — 构建扩展 RTM

对于阶段 3 矩阵中的每个 TR-ID，增加：
- **Story**：引用该 TR-ID 的 story 文件路径（可能有多个）
- **Test File**：story 的 Test Evidence 部分中声明的测试文件路径
- **Test Status**：COVERED（测试文件存在）/ MISSING（声明了路径但未找到）
  / NONE（未声明测试路径，story 类型可能是 Visual/Feel/UI）/
  NO STORY（该需求还没有对应的 story——前期预制作缺口）

扩展矩阵格式：

```
## Requirements Traceability Matrix (RTM)

| TR-ID | GDD | Requirement | ADR | Story | Test File | Test Status |
|-------|-----|-------------|-----|-------|-----------|-------------|
| TR-combat-001 | combat.md | Hitbox < 1 frame | ADR-0003 | story-001-hitbox.md | tests/unit/combat/hitbox_test.gd | COVERED |
| TR-combat-002 | combat.md | Combo window | — | story-002-combo.md | — | NONE (Visual/Feel) |
| TR-inventory-001 | inventory.md | Persistent storage | ADR-0005 | — | — | NO STORY |
```

RTM 覆盖摘要：
- COVERED：[N] —— 具备 ADR + story + 通过测试的需求
- MISSING test：[N] —— story 存在但找不到测试文件
- NO STORY：[N] —— 有 ADR 但尚无 story 的需求
- NO ADR：[N] —— 没有架构覆盖的需求（来自阶段 3 的缺口）
- 完整链路（COVERED）：[N/total] ([%])

---

## 阶段 4：跨 ADR 冲突检测

将每个 ADR 与其他所有 ADR 进行比较，以检测矛盾。出现以下情况时，
视为存在冲突：

- **数据所有权冲突**：两个 ADR 都声称对同一数据拥有排他所有权
- **集成契约冲突**：ADR-A 假定 System X 具有接口 Y，但
  ADR-B 将 System X 定义为不同的接口
- **性能预算冲突**：ADR-A 为物理分配 N ms，ADR-B 为 AI 分配
  N ms，两者合计超出总帧预算
- **依赖循环**：ADR-A 说明 System X 在 Y 之前初始化；ADR-B 又说明 Y
  在 X 之前初始化
- **架构模式冲突**：ADR-A 对某个子系统采用事件驱动通信；
  ADR-B 对同一子系统采用直接函数调用
- **状态管理冲突**：两个 ADR 为同一游戏状态定义了控制权
  （例如 Combat ADR 与 Character ADR 都声称拥有 health 值）

对于发现的每个冲突：

```
## Conflict: [ADR-NNNN] vs [ADR-MMMM]
Type: [Data ownership / Integration / Performance / Dependency / Pattern / State]
ADR-NNNN claims: [...]
ADR-MMMM claims: [...]
Impact: [What breaks if both are implemented as written]
Resolution options:
  1. [Option A]
  2. [Option B]
```

### ADR 依赖顺序

完成冲突检测后，分析所有 ADR 之间的依赖图：

1. **收集每个 ADR 的 “ADR Dependencies” 部分中的所有 `Depends On` 字段**
2. **拓扑排序**：确定正确的实施顺序——无依赖的 ADR
   先实现（Foundation），依赖这些 ADR 的随后，依此类推。
3. **标记未解决依赖**：如果 ADR-A 的 “Depends On” 字段引用了某个
   仍处于 `Proposed` 状态、或根本不存在的 ADR，则标记出来：
   ```
   ⚠️  ADR-0005 depends on ADR-0002 — but ADR-0002 is still Proposed.
       ADR-0005 cannot be safely implemented until ADR-0002 is Accepted.
   ```
4. **循环检测**：如果 ADR-A 依赖 ADR-B，且 ADR-B 又依赖 ADR-A（直接或
   传递性依赖），则标记为 `DEPENDENCY CYCLE`：
   ```
   🔴 DEPENDENCY CYCLE: ADR-0003 → ADR-0006 → ADR-0003
      This cycle must be broken before either can be implemented.
   ```
5. **输出推荐实施顺序**：
   ```
   ### Recommended ADR Implementation Order (topologically sorted)
   Foundation (no dependencies):
     1. ADR-0001: [title]
     2. ADR-0003: [title]
   Depends on Foundation:
     3. ADR-0002: [title] (requires ADR-0001)
     4. ADR-0005: [title] (requires ADR-0003)
   Feature layer:
     5. ADR-0004: [title] (requires ADR-0002, ADR-0005)
   ```

---

## 阶段 5：引擎兼容性交叉检查

在所有 ADR 中，检查引擎一致性：

### 版本一致性
- 所有提到引擎版本的 ADR，是否都指向同一个版本？
- 如果任何 ADR 是为旧版本引擎编写的，将其标记为可能已过时

### 截止点后 API 一致性
- 收集所有 ADR 中的 “Post-Cutoff APIs Used” 字段
- 对每项内容，依据相关模块参考文档进行验证
- 检查是否有两个 ADR 对同一个截止点后 API 作出相互矛盾的假设

### 已弃用 API 检查
- 在所有 ADR 中 Grep `deprecated-apis.md` 里列出的 API 名称
- 标记所有引用了已弃用 API 的 ADR

### 缺失引擎兼容性章节
- 列出完全缺少 Engine Compatibility 章节的 ADR
- 这些都是盲点——它们的引擎假设未知

输出格式：
```
### Engine Audit Results
Engine: [name + version]
ADRs with Engine Compatibility section: X / Y total

Deprecated API References:
  - ADR-0002: uses [deprecated API] — deprecated since [version]

Stale Version References:
  - ADR-0001: written for [older version] — current project version is [version]

Post-Cutoff API Conflicts:
  - ADR-0004 and ADR-0007 both use [API] with incompatible assumptions
```

---

### 引擎专家会诊

完成上述引擎审计后，通过 Task 启动**主要引擎专家**，获取领域专家的第二意见：
- 读取 `.Codex/docs/technical-preferences.md` 中的 `Engine Specialists` 部分以获取主要专家
- 如果没有配置引擎，则跳过此会诊
- 启动 `subagent_type: [primary specialist]`，并提供：所有包含引擎特定决策或
  `Post-Cutoff APIs Used` 字段的 ADR、引擎参考文档，以及阶段 5 的审计结论。要求其：
  1. 确认或质疑每条审计结论——专家可能了解参考文档中未体现的引擎细节
  2. 识别 ADR 中审计可能遗漏的引擎特定反模式（例如使用错误的 Godot 节点类型、Unity 组件耦合、Unreal 子系统误用）
  3. 标记那些对引擎行为作出假设、但与实际锁定版本不符的 ADR

将额外发现纳入阶段 5 输出中的 `### Engine Specialist Findings` 小节。
这些结论会进入最终裁决——专家识别出的问题与审计识别出的问题具有同等权重。

---

## 阶段 5b：设计修订标记（Architecture → GDD 反馈）

对于阶段 5 中每一项**高风险引擎发现**，检查是否有任何 GDD 作出了
与已验证引擎现实相矛盾的假设。

需要重点检查的情况：

1. **截止点后 API 行为与训练数据假设不同**：如果某个 ADR
   记录了一个已验证的 API 行为，而该行为不同于默认的 LLM 假设，
   检查所有引用相关系统的 GDD。查找那些围绕旧的（假定的）行为
   编写的设计规则。

2. **ADR 中记录的已知引擎限制**：如果某个 ADR 记录了某项已知引擎限制
   （例如 “Jolt ignores HingeJoint3D damp”、“D3D12 is now the default backend”），检查
   围绕受影响功能设计机制的 GDD。

3. **已弃用 API 冲突**：如果阶段 5 标记出某个 ADR 使用了已弃用 API，
   检查是否有任何 GDD 包含依赖该已弃用 API 行为的机制。

对于发现的每个冲突，将其记录在 GDD Revision Flags 表中：

```
### GDD Revision Flags (Architecture → Design Feedback)
These GDD assumptions conflict with verified engine behaviour or accepted ADRs.
The GDD should be revised before its system enters implementation.

| GDD | Assumption | Reality (from ADR/engine-reference) | Action |
|-----|-----------|--------------------------------------|--------|
| combat.md | "Use HingeJoint3D damp for weapon recoil" | Jolt ignores damp — ADR-0003 | Revise GDD |
```

如果未发现修订标记，写明：“No GDD revision flags — all GDD assumptions
are consistent with verified engine behaviour.”

询问：“Should I flag these GDDs for revision in the systems index?”
- 如果回答 yes：将相关系统的 Status 字段更新为 "Needs Revision"，
  并在相邻的 Notes/Description 列中添加简短行内说明，解释冲突。
  写入前先请求批准。
  （**不要**使用类似 "Needs Revision (Architecture Feedback)" 这样的括号附加说明——其他技能
  依赖精确匹配字符串 "Needs Revision"，括号说明会破坏匹配。）

---

## 阶段 6：架构文档覆盖情况

如果存在 `docs/architecture/architecture.md`，则根据 GDD 对其进行验证：

- `systems-index.md` 中的每个系统是否都出现在架构层次中？
- 数据流部分是否覆盖了 GDD 中定义的所有跨系统通信？
- API 边界是否支持 GDD 中的所有集成需求？
- 架构文档中是否存在没有对应 GDD 的系统
  （孤立架构）？

---

## 阶段 7：输出评审报告

```
## Architecture Review Report
Date: [date]
Engine: [name + version]
GDDs Reviewed: [N]
ADRs Reviewed: [M]

---

### Traceability Summary
Total requirements: [N]
✅ Covered: [X]
⚠️ Partial: [Y]
❌ Gaps: [Z]

### Coverage Gaps (no ADR exists)
For each gap:
  ❌ TR-[id]: [GDD] → [system] → [requirement]
     Suggested ADR: "/architecture-decision [suggested title]"
     Domain: [Physics/Rendering/etc]
     Engine Risk: [LOW/MEDIUM/HIGH]

### Cross-ADR Conflicts
[List all conflicts from Phase 4]

### ADR Dependency Order
[Topologically sorted implementation order from Phase 4 — dependency ordering section]
[Unresolved dependencies and cycles if any]

### GDD Revision Flags
[GDD assumptions that conflict with verified engine behaviour — from Phase 5b]
[Or: "None — all GDD assumptions consistent with verified engine behaviour"]

### Engine Compatibility Issues
[List all engine issues from Phase 5]

### Architecture Document Coverage
[List missing systems and orphaned architecture from Phase 6]

---

### Verdict: [PASS / CONCERNS / FAIL]

PASS: All requirements covered, no conflicts, engine consistent
CONCERNS: Some gaps or partial coverage, but no blocking conflicts
FAIL: Critical gaps (Foundation/Core layer requirements uncovered),
      or blocking cross-ADR conflicts detected

### Blocking Issues (must resolve before PASS)
[List items that must be resolved — FAIL verdict only]

### Required ADRs
[Prioritised list of ADRs to create, most foundational first]
```

---

## 阶段 8：写入并更新可追踪性索引

使用 `AskUserQuestion` 获取写入批准：
- “Review complete. What would you like to write?”
  - [A] 写入全部三个文件（评审报告 + 可追踪性索引 + TR 注册表）
  - [B] 仅写入评审报告 —— `docs/architecture/architecture-review-[date].md`
  - [C] 暂不写入任何内容 —— 我需要先审阅结论

### RTM 输出（仅 `rtm` 模式）

对于 `rtm` 模式，额外询问：“May I write the full Requirements Traceability
Matrix to `docs/architecture/requirements-traceability.md`?”

RTM 文件格式：

```markdown
# Requirements Traceability Matrix (RTM)

> Last Updated: [date]
> Mode: /architecture-review rtm
> Coverage: [N]% full chain complete (GDD → ADR → Story → Test)

## How to read this matrix

| Column | Meaning |
|--------|---------|
| TR-ID | Stable requirement ID from tr-registry.yaml |
| GDD | Source design document |
| ADR | Architectural decision governing implementation |
| Story | Story file that implements this requirement |
| Test File | Automated test file path |
| Test Status | COVERED / MISSING / NONE / NO STORY |

## Full Traceability Matrix

| TR-ID | GDD | Requirement | ADR | Story | Test File | Status |
|-------|-----|-------------|-----|-------|-----------|--------|
[Full matrix rows from Phase 3b]

## Coverage Summary

| Status | Count | % |
|--------|-------|---|
| COVERED — full chain complete | [N] | [%] |
| MISSING test — story exists, no test | [N] | [%] |
| NO STORY — ADR exists, not yet implemented | [N] | [%] |
| NO ADR — architectural gap | [N] | [%] |
| **Total requirements** | **[N]** | **100%** |

## Uncovered Requirements (Priority Fix List)

Requirements where the full chain is broken, prioritised by layer:

### Foundation layer gaps
[list with suggested action per gap]

### Core layer gaps
[list]

### Feature / Presentation layer gaps
[list — lower priority]

## History

| Date | Full Chain % | Notes |
|------|-------------|-------|
| [date] | [%] | Initial RTM |
```

### TR 注册表更新

还要询问：“May I update `docs/architecture/tr-registry.yaml` with new requirement
IDs from this review?”

如果回答 yes：
- **追加**本次评审前注册表中不存在的任何新 TR-ID
- **更新**那些 GDD 措辞发生变化的条目的 `requirement` 文本和 `revised` 日期
  （ID 保持不变）
- **标记**那些 GDD 需求已不再存在的注册表条目为 `status: deprecated`
  （在标记 deprecated 前先与用户确认）
- **绝不**重新编号或删除现有条目
- 更新顶部的 `last_updated` 和 `version` 字段

这样可以确保所有未来的 story 文件都能引用稳定的 TR-ID，并在后续每次
架构评审中持续保持一致。

### Reflexion 日志更新

写入评审报告后，将阶段 4 中发现的任何 🔴 CONFLICT 条目追加到
`docs/consistency-failures.md`（如果该文件存在）：

```markdown
### [YYYY-MM-DD] — /architecture-review — 🔴 CONFLICT
**Domain**: Architecture / [specific domain e.g. State Ownership, Performance]
**Documents involved**: [ADR-NNNN] vs [ADR-MMMM]
**What happened**: [specific conflict — what each ADR claims]
**Resolution**: [how it was or should be resolved]
**Pattern**: [generalised lesson for future ADR authors in this domain]
```

只追加 CONFLICT 条目——不要记录 GAP 条目（在架构尚未完整前，
缺少 ADR 是预期现象）。如果文件缺失，不要创建——仅在其已存在时追加。

### 会话状态更新

在写入所有已批准文件后，静默追加到
`production/session-state/active.md`：

    ## Session Extract — /architecture-review [date]
    - Verdict: [PASS / CONCERNS / FAIL]
    - Requirements: [N] total — [X] covered, [Y] partial, [Z] gaps
    - New TR-IDs registered: [N, or "None"]
    - GDD revision flags: [comma-separated GDD names, or "None"]
    - Top ADR gaps: [top 3 gap titles from the report, or "None"]
    - Report: docs/architecture/architecture-review-[date].md

如果 `active.md` 不存在，则以该内容块作为初始内容创建它。
在对话中确认：“Session state updated.”

可追踪性索引格式：

```markdown
# Architecture Traceability Index
Last Updated: [date]
Engine: [name + version]

## Coverage Summary
- Total requirements: [N]
- Covered: [X] ([%])
- Partial: [Y]
- Gaps: [Z]

## Full Matrix
[Complete traceability matrix from Phase 3]

## Known Gaps
[All ❌ items with suggested ADRs]

## Superseded Requirements
[Requirements whose GDD was changed after the ADR was written]
```

---

## 阶段 9：交接

在完成评审并写入已批准文件后，给出：

1. **即时行动**：列出应优先创建的 3 个 ADR（优先高影响缺口，
   Foundation 层优先于 Feature 层）
2. **关卡指引**：“当所有阻塞问题都解决后，运行 `/gate-check
   pre-production` 以推进”
3. **重新运行触发条件**：“每写完一个新 ADR 后，重新运行 `/architecture-review`
   以验证覆盖情况是否改善”

然后以 `AskUserQuestion` 结束：
- “Architecture review complete. What would you like to do next?”
  - [A] 编写缺失的 ADR —— 开启一个新会话并运行 `/architecture-decision [system]`
  - [B] 运行 `/gate-check pre-production` —— 如果所有阻塞缺口都已解决
  - [C] 本次会话先到这里

---

## 错误恢复协议

如果任何启动的 agent 返回 BLOCKED、报错或未能完成：

1. **立即报告**：在继续之前报告 `"[AgentName]: BLOCKED — [reason]"`
2. **评估依赖**：如果被阻塞 agent 的输出是后续阶段所必需的，
   未经用户输入，不要继续推进到该阶段之后
3. 通过 `AskUserQuestion` **提供选项**，给出三种选择：
   - 跳过该 agent，并在最终报告中注明该缺口
   - 以更小范围重试（更少 GDD、单系统聚焦）
   - 在此停止，先解决阻塞问题
4. **始终生成部分报告**——输出已完成的内容，避免工作丢失

---

## 协作协议

1. **静默读取**——不要叙述每个文件的读取过程
2. **展示矩阵**——在提出任何请求之前先展示完整可追踪性矩阵；
   让用户先看到当前状态
3. **不要猜测**——如果某项需求有歧义，就问：“Is [X] a technical
   requirement or a design preference?”
4. **写入前先询问**——写入报告文件前必须始终确认
5. **非阻塞**——结论仅供建议；即使结果为 CONCERNS 甚至 FAIL，
   是否继续仍由用户决定
