name: design-system
description: "面向单个游戏系统的分节式 GDD 引导编写。收集现有文档上下文，协作完成每个必需章节，并增量写入文件。"
argument-hint: "<system-name> [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Task, AskUserQuestion, TodoWrite
---

当此 skill 被调用时：

## 1. 解析参数并校验

提取 `--review [full|lean|solo]`（如果存在）并将其存储为本次运行的 review mode
覆盖项（参见 `.claude/docs/director-gates.md`）。

系统名称或 retrofit 路径是**必需的**。如果缺失，失败并输出：
> "用法：`/design-system <system-name>` —— 例如：`/design-system movement`
> 或者，要为现有 GDD 补齐空缺：`/design-system retrofit design/gdd/[system-name].md`
> 先运行 `/map-systems` 创建系统索引，然后使用此 skill
> 编写单个系统的 GDD。"

**检测 retrofit 模式：**
如果参数以 `retrofit` 开头，或者参数是一个指向
`design/gdd/` 下现有 `.md` 文件的文件路径，则进入**retrofit 模式**：

1. 读取现有 GDD 文件。
2. 识别 8 个必需章节中已存在的部分（扫描章节标题）。
   必需章节：概述、玩家幻想、详细设计/规则、公式、
   边界情况、依赖关系、调优旋钮、验收标准。
3. 识别哪些章节只包含占位文本（`[待设计]` 或
   等价内容 - 空白、单独一行，或明显不完整）。
4. 在做任何事之前先向用户展示：
   ```
   ## Retrofit: [System Name]
   文件: design/gdd/[filename].md

   已写好的章节（不会被修改）：
   ✓ [章节名]
   ✓ [章节名]

   缺失或不完整的章节（将被编写）：
   ✗ [章节名] — 缺失
   ✗ [章节名] — 仅占位符
   ```
5. 问： "要我填补这 [N] 个缺失章节吗？我不会修改任何已有内容。"
6. 如果用户同意：照常进入**第 2 阶段（收集上下文）**，但在**第 3 阶段**
   跳过创建骨架（文件已存在），在**第 4 阶段**跳过
   已经完成的章节。只对缺失/
   不完整的章节运行章节循环。
7. **绝不覆盖已有章节内容。** 使用 Edit tool 仅替换
   `[待设计]` 占位符或空章节正文。

如果**不是** retrofit 模式，将系统名称规范化为 kebab-case 用于
文件名（例如 `"combat system"` 变为 `combat-system`）。

---

## 2. 收集上下文（读取阶段）

在向用户询问任何事情之前，先读取所有相关上下文。
这是此 skill 相比临时设计的主要优势——它带着信息而来。

### 2a：必读项

- **游戏概念**：读取 `design/gdd/game-concept.md` — 如果缺失则失败：
  > "未找到游戏概念。先运行 `/brainstorm`。"
- **系统索引**：读取 `design/gdd/systems-index.md` — 如果缺失则失败：
  > "未找到系统索引。先运行 `/map-systems` 来映射你的系统。"
- **目标系统**：在索引中找到该系统。如果未列出，提示：
  > "[system-name] 不在系统索引中。你希望把它添加进去，还是
  > 将它作为索引外系统来设计？"
- **实体注册表**：如果存在，读取 `design/registry/entities.yaml`。
  提取所有被此系统引用或相关的条目（grep
  `referenced_by.*[system-name]` 和 `source.*[system-name]`）。将这些内容
  作为**已知事实**保留在上下文中——其他 GDD 已经
  确立的值，而此 GDD 不得与之冲突。
- **反思日志**：如果存在，读取 `docs/consistency-failures.md`。
  提取 Domain 与此系统类别匹配的条目。它们是
  反复出现的冲突模式——在第 2d 阶段的上下文摘要中将其呈现为
  “过往失败模式”，让用户知道此领域以前出现过哪些错误。

### 2b：依赖读取

从系统索引中识别：
- **上游依赖**：此系统依赖的系统。若其 GDD 存在则读取（这些包含此系统必须遵守的决策）。
- **下游依赖者**：依赖此系统的系统。若其 GDD 存在则读取（这些包含此系统必须满足的预期）。

对于每个已存在的依赖 GDD，在上下文中提取并保留：
- 关键接口（系统之间有哪些数据流）
- 引用此系统输出的公式
- 假设此系统行为的边界情况
- 输入此系统的调优旋钮

### 2c：可选读取

- **游戏支柱**：如果存在，读取 `design/gdd/game-pillars.md`
- **现有 GDD**：如果存在，读取 `design/gdd/[system-name].md`（继续，不要从头开始）
- **相关 GDD**：Glob `design/gdd/*.md` 并读取任何主题相关的文档
  （例如，如果设计的系统与另一系统在范围上重叠，即使不是正式依赖，也要读取相关 GDD）

### 2d：向用户呈现上下文摘要

在开始设计工作之前，向用户提供简要摘要：

> **正在设计： [System Name]**
> - 优先级： [来自索引] | 层级： [来自索引]
> - 依赖于： [列表，注明哪些已有 GDD，哪些尚未设计]
> - 被依赖于： [列表，注明哪些已有 GDD，哪些尚未设计]
> - 需要遵守的现有决策： [来自依赖 GDD 的关键约束]
> - 支柱对齐： [此系统主要服务于哪些支柱]
> - **已知跨系统事实（来自注册表）：**
>   - [entity_name]: [attribute]=[value], [attribute]=[value]（由 [source GDD] 拥有）
>   - [item_name]: [attribute]=[value], [attribute]=[value]（由 [source GDD] 拥有）
>   - [formula_name]: variables=[list], output=[min–max]（由 [source GDD] 拥有）
>   - [constant_name]: [value] [unit]（由 [source GDD] 拥有）
>   *(这些值已锁定——如果此 GDD 需要不同值，请在写入前先暴露冲突。不要默默使用不同数字。)*
>
> 如果没有相关的注册表条目：省略“已知跨系统事实”部分。

如果任何上游依赖尚未设计，发出警告：
> "[dependency] 还没有 GDD。我们需要对它的接口做出假设。
> 考虑先设计它，或者我们可以定义预期契约并将其标记为暂定。"

### 2e：技术可行性预检

在请用户开始设计之前，加载引擎上下文并呈现任何
会影响设计的约束或知识空白。

**步骤 1 — 确定此系统的引擎域：**
将系统类别（来自 systems-index.md）映射到一个引擎域：

| 系统类别 | 引擎域 |
|----------------|--------------|
| 战斗、物理、碰撞 | 物理 |
| 渲染、视觉特效、着色器 | 渲染 |
| UI、HUD、菜单 | UI |
| 音频、音效、音乐 | 音频 |
| AI、路径规划、行为树 | 导航 / 脚本 |
| 动画、IK、骨骼 | 动画 |
| 联机、多人、同步 | 联网 |
| 输入、控制、按键绑定 | 输入 |
| 存档/加载、持久化、数据 | 核心 |
| 对话、任务、叙事 | 脚本 |

**步骤 2 — 读取引擎上下文（如果可用）：**
- 读取 `.claude/docs/technical-preferences.md` 以识别引擎和版本
- 如果已配置引擎，读取 `docs/engine-reference/[engine]/VERSION.md`
- 如果存在，读取 `docs/engine-reference/[engine]/modules/[domain].md`
- 读取 `docs/engine-reference/[engine]/breaking-changes.md` 中与该域相关的条目
- Glob `docs/architecture/adr-*.md` 并读取任何域匹配的 ADR
  （检查 Engine Compatibility 表中的 “Domain” 字段）

**步骤 3 — 呈现可行性简报：**

如果存在引擎参考文档，在开始设计前先展示：

```
## 技术可行性简报: [System Name]
引擎: [name + version]
域: [domain]

### 已验证的引擎能力（针对 [version]）
- [与此系统相关的能力]
- [能力 2]

### 将塑造此设计的引擎约束
- [来自 engine-reference 或现有 ADR 的约束]

### 知识空白（在承诺之前需要验证）
- [此设计可能依赖的截断后特性 — 标记为 HIGH/MEDIUM 风险]

### 约束此系统的现有 ADR
- ADR-XXXX: [决策摘要] — 意味着 [对此 GDD 的影响]
  （或 "暂无"）
```

如果没有引擎参考文档（引擎尚未配置），显示简短说明：
> "尚未配置引擎——跳过技术可行性检查。如果你还没有运行过 `/setup-engine`，请先运行它，再进入架构阶段。"

**步骤 4 — 继续前先提问：**

使用 `AskUserQuestion`：
- "在我们开始之前，还有什么约束要补充，还是我们按这些已记录的约束继续？"
  - 选项："按这些已记录的约束继续", "先添加一个约束", "我需要查看引擎文档——先暂停"

---

使用 `AskUserQuestion`：
- "准备开始设计 [system-name] 吗？"
  - 选项："是，开始吧", "先给我看更多上下文", "先设计一个依赖"

---

## 3. 创建文件骨架

一旦用户确认，**立即**创建带有空章节标题的 GDD 文件。
这样增量写入就有了目标。

使用 `.claude/docs/templates/game-design-document.md` 中的模板结构：

```markdown
# [System Name]

> **状态**: 设计中
> **作者**: [user + agents]
> **最后更新**: [today's date]
> **实现支柱**: [from context]

## 概述

[待设计]

## 玩家幻想

[待设计]

## 详细设计

### 核心规则

[待设计]

### 状态与转换

[待设计]

### 与其他系统的交互

[待设计]

## 公式

[待设计]

## 边界情况

[待设计]

## 依赖关系

[待设计]

## 调优旋钮

[待设计]

## 视觉/音频需求

[待设计]

## UI 需求

[待设计]

## 验收标准

[待设计]

## 待解问题

[待设计]
```

问： "我可以在 `design/gdd/[system-name].md` 创建骨架文件吗？"

写入后，如果 `production/session-state/active.md` 不存在，则创建它，然后更新为：
- Task: 正在设计 [system-name] GDD
- Current section: Starting（已创建骨架）
- File: design/gdd/[system-name].md

---

## 4. 逐节设计

按顺序逐个章节推进。对于**每个章节**，遵循这个循环：

### 章节循环

```
上下文  ->  问题  ->  选项  ->  决策  ->  草案  ->  批准  ->  写入
```

1. **上下文**：说明本章节需要包含什么，并指出来自依赖 GDD 的相关决策约束。

2. **问题**：提出与本章节相关的澄清问题。对受限问题使用
   `AskUserQuestion`，对开放式探索使用对话文本。

3. **选项**：如果该章节涉及设计选择（而不仅仅是文档记录），
   提供 2-4 种方法及其优缺点。先在对话文本中解释理由，再使用
   `AskUserQuestion` 捕获决策。

4. **决策**：用户选择一种方法或提供自定义方向。

5. **草案**：用对话文本写出该章节内容供审阅。标出任何针对尚未设计依赖的暂定假设。

6. **批准**：询问 "批准本章节，还是要修改？"

7. **写入**：使用 Edit tool 将 `[待设计]` 占位符替换为已批准内容。确认写入。

8. **注册表冲突检查**（仅限 C 和 D 节——详细设计与公式）：
   写入后，扫描该章节内容中是否有与注册表中出现的实体名、物品名、公式名和数值常量匹配的内容。
   对于每个匹配项：
   - 将刚写入的值与注册表条目比较。
   - 如果不同：**立即暴露冲突**，然后再开始下一章。
     不要继续默默推进。
     > "注册表冲突： [name] 在 [source GDD] 中注册为 [registry_value]。
     > 该章节刚写入的是 [new_value]。哪一个是正确的？"
   - 如果是新内容（不在注册表中）：将其标记为候选注册项
     （将在第 5 阶段处理）。

每写完一个章节，都更新 `production/session-state/active.md`，记录
已完成的章节名。

### 分节指导

每个章节都有独特的设计考量，并可能受益于专家 agent：

---

### A 节：概述

**目标**：用一段话让陌生人也能读懂。

**要问的问题**：
- 这个系统一句话是什么？
- 玩家如何与它交互？（主动/被动/自动）
- 这个系统为什么存在——没有它游戏会失去什么？

**交叉引用**：检查描述是否与系统索引对其的描述一致。标出差异。

---

### B 节：玩家幻想

**目标**：情感目标——玩家应该*感觉*到什么。

**要问的问题**：
- 这个系统服务于什么情绪或力量幻想？
- 哪些参考游戏最能体现这种感觉？具体是什么塑造了它？
- 这是一个“你乐于参与的系统”，还是“你不会注意到的基础设施”？

**交叉引用**：必须与游戏支柱一致。如果该系统服务于某个支柱，请引用相关的支柱文本。

---

### C 节：详细设计（核心规则、状态、交互）

**目标**：一份程序员无需追问即可实现的无歧义规格。

这通常是最长的部分。将其拆分为子章节：

1. **核心规则**：基础机制。对顺序流程使用编号规则，对属性使用项目符号。
2. **状态与转换**：如果系统有状态，映射每一个状态以及每一种有效转换。使用表格。
3. **与其他系统的交互**：对于每个依赖（上游和下游），说明流入什么数据、流出什么数据，以及谁拥有接口。

**要问的问题**：
- 带我一步一步过一遍这个系统的典型使用过程
- 玩家面临哪些决策点？
- 玩家不能做什么？（约束和能力同样重要）

**代理分工**：对于复杂机制，使用 Task tool 委派给
`game-designer` 做高层设计评审，或委派给 `systems-designer` 做详细机制建模。提供第 2 阶段收集到的完整上下文。

**交叉引用**：对于列出的每个交互，验证它是否与依赖 GDD 的规定一致。如果某个依赖定义了一个值或公式，而此系统期望不同内容，标记冲突。

---

### D 节：公式

**目标**：所有数学公式都要写明，变量定义完整、范围明确，并注明边界情况。

**完成引导——每个公式都必须以此精确结构开头：**

```
The [formula_name] formula is defined as:

`[formula_name] = [expression]`

**Variables:**
| Variable | Symbol | Type | Range | Description |
|----------|--------|------|-------|-------------|
| [name] | [sym] | float/int | [min–max] | [what it represents] |

**Output Range:** [min] to [max] under normal play; [behaviour at extremes]
**Example:** [worked example with real numbers]
```

不要写 `[Formula TBD]`，也不要在没有变量表的情况下用散文描述公式。
没有定义变量的公式无法在不靠猜测的情况下实现。

**要问的问题**：
- 这个系统执行哪些核心计算？
- 缩放应该是线性的、对数的，还是分段的？
- 在游戏前期/中期/后期，输出范围应该是什么？

**代理分工**：对于公式密集型系统，通过 Task tool 委派给
`systems-designer`。提供：
- 第 C 节的核心规则（已经写入文件）
- 用户的调优目标
- 来自依赖 GDD 的平衡上下文

该 agent 应返回带变量表和预期输出范围的候选公式。向用户展示这些内容以供审阅，然后再批准。

**交叉引用**：如果依赖 GDD 定义了一个为此系统提供输入的公式，明确引用它。不要重新发明——要建立连接。

---

### E 节：边界情况

**目标**：明确处理异常情况，避免其演变为 bug。

**完成引导——每个边界情况都要按以下格式：**
- **如果 [condition]**： [exact outcome]。[如果不明显则加上理由]

示例（根据游戏领域调整术语）：
- **如果 [resource] 在 [protective condition] 处于激活状态时降到 0**：保持在最小值，直到条件结束，然后应用后果。
- **如果两个 [trigger/event] 同时触发**：按 [defined priority order] 解决；平局使用 [defined tiebreak rule]。

不要写模糊条目如“适当处理”——每一条都必须说明准确的
条件和准确的解决方式。没有解决方案的边界情况是开放设计问题，
不是规格。

**要问的问题**：
- 在 0、最大值或越界值时会发生什么？
- 当两个规则同时适用时会发生什么？
- 如果玩家发现了非预期交互会怎样？（识别退化策略）

**代理分工**：对于交互复杂的系统，委派给
`systems-designer` 从公式空间中识别边界情况。对于叙事系统，咨询 `narrative-director` 获取会破坏故事的边界情况。

**交叉引用**：检查边界情况是否与依赖 GDD 一致。如果某个依赖定义了一个本系统可能违反的下限、上限或解决规则，标记出来。

---

### F 节：依赖关系

**目标**：带方向和性质地映射每一个系统连接。

此部分会从上下文收集阶段预先填充一部分。展示
已知的系统索引依赖并询问：
- 我遗漏了哪些依赖？
- 对于每个依赖，具体的数据接口是什么？
- 哪些依赖是硬依赖（没有它系统无法运行），哪些是软依赖
  （有它更好，但没有也能工作）？

**交叉引用**：此部分必须双向一致。如果此系统
列出“依赖 Combat”，那么 Combat GDD 也应该列出“被 [此系统] 依赖”。标记任何单向依赖以便修正。

---

### G 节：调优旋钮

**目标**：每一个设计师可调的值，都要有安全范围和极端行为。

**要问的问题**：
- 设计师可以在不改代码的情况下调哪些值？
- 对每个旋钮，如果设得过高会坏什么？过低又会怎样？
- 哪些旋钮彼此相互影响？（改 A 会让 B 失去意义）

**代理分工**：如果公式很复杂，委派给 `systems-designer`
从公式变量推导出调优旋钮。

**交叉引用**：如果依赖 GDD 列出会影响此系统的调优旋钮，
在这里引用它们。不要创建重复旋钮——指出唯一事实来源。

---

### H 节：验收标准

**目标**：可测试的条件，用来证明系统按设计工作。

**完成引导——每条标准都要用 Given-When-Then 格式：**
- **GIVEN** [initial state], **WHEN** [action or trigger], **THEN** [measurable outcome]

示例（根据游戏领域调整术语）：
- **GIVEN** [initial state], **WHEN** [player action or system trigger], **THEN** [specific measurable outcome].
- **GIVEN** [a constraint is active], **WHEN** [player attempts an action], **THEN** [feedback shown and action result].

至少包含：第 C 节中每条核心规则的一个标准，以及第 D 节中每个
公式的一个标准。不要写“系统按设计工作”——每条标准都必须能被 QA
测试人员独立验证，而无需阅读 GDD。

**要问的问题**：
- 证明它有效的最小测试集是什么？
- 这个系统获得的性能预算是多少？（帧时间、内存）
- QA 测试人员会先检查什么？

**交叉引用**：包含验证跨系统交互工作的标准，
而不仅仅是此系统自身。

---

### 可选章节：视觉/音频、UI 需求、待解问题

这些章节包含在模板中，但不属于 8 个必需章节。等必需章节完成后再提供：

使用 `AskUserQuestion`：
- "这 8 个必需章节已经完成。你还想定义视觉/音频需求、UI 需求，或者记录待解问题吗？"
  - 选项："是，三个都要", "只要待解问题", "跳过——我以后再补"

对于**视觉/音频**：如果需要细节，可与 `art-director` 和 `audio-director` 协调。通常在 GDD 阶段只需简短说明。

对于**UI 需求**：对复杂 UI 系统与 `ux-designer` 协调。写完此章节后，检查它是否包含真实内容（不仅仅是
`[待设计]` 或说明该系统没有 UI）。如果确实有真实的 UI 需求，立即输出此标记：

> **📌 UX 标记 — [System Name]**：此系统有 UI 需求。
> 在第 4 阶段（前期制作）中，在编写史诗项之前先运行 `/ux-design`
> 为此系统贡献的每个屏幕或 HUD 元素创建 UX 规格。
> 引用 UI 的故事项应引用 `design/ux/[screen].md`，而不是直接引用 GDD。
>
> 如果你更新系统索引，也请在该系统的系统索引中记录此项。

对于**待解问题**：记录设计过程中出现但尚未完全解决的任何内容。
每个问题都应有负责人和目标解决日期。

---

## 5. 设计后验证

所有章节写完后：

### 5a：自检

从文件中重新读取完整 GDD（不要从对话记忆中读取——文件才是唯一事实来源）。验证：
- 8 个必需章节都有真实内容（不是占位符）
- 公式引用的变量已定义
- 边界情况有解决方案
- 依赖关系已列出接口
- 验收标准可测试

### 5a-bis：创意总监支柱审查

在最终定稿前，使用 Task 通过 gate **CD-GDD-ALIGN**（`.claude/docs/director-gates.md`）派发 `creative-director`。

传入：已完成的 GDD 文件路径、游戏支柱（来自 `design/gdd/game-concept.md` 或 `design/gdd/game-pillars.md`）、MDA aesthetics target。

按 `director-gates.md` 中的标准规则处理 verdict。解决后，在 GDD 状态头中记录 verdict：
`> **Creative Director Review (CD-GDD-ALIGN)**: APPROVED [date] / CONCERNS (accepted) [date] / REVISED [date]`

---

### 5b：更新实体注册表

扫描完成的 GDD，找出应该登记的跨系统事实：
- 带有数值或掉落的命名实体（敌人、NPC、Boss）
- 带有数值、权重或类别的命名物品
- 带有已定义变量和输出范围的命名公式
- 在多个地方按值引用的命名常量

对于每个候选项，检查它是否已经存在于 `design/registry/entities.yaml` 中：
```
Grep pattern="  - name: [candidate_name]" path="design/registry/entities.yaml"
```

展示摘要：
```
来自此 GDD 的注册表候选项：
  新增（尚未注册）：
    - [entity_name] [entity]: [attribute]=[value], [attribute]=[value]
    - [item_name] [item]: [attribute]=[value], [attribute]=[value]
    - [formula_name] [formula]: variables=[list], output=[min–max]
  已注册（将更新 referenced_by）：
    - [constant_name] [constant]: value=[N] ← 与注册表一致 ✅
```

问： "我可以使用这些 [N] 个新条目更新 `design/registry/entities.yaml` 并更新现有条目的 `referenced_by` 吗？"

如果同意：追加新条目并更新 `referenced_by` 数组。绝不要在未先暴露冲突的情况下修改现有的 `value` / 属性字段。

### 5c：提供设计评审

展示完成摘要：

> **GDD 已完成： [System Name]**
> - 已写章节： [list]
> - 暂定假设： [列出关于尚未设计依赖的假设]
> - 已发现的跨系统冲突： [列表或 "无"]

使用 `AskUserQuestion`：
- "现在运行 `/design-review` 来验证 GDD 吗？"
  - 选项："是，现在运行评审", "我先自己审查", "跳过评审"

如果同意，在已完成的文件上调用 design-review skill。

### 5d：更新系统索引

在 GDD 完成后（以及可选评审之后）：

- 读取系统索引
- 更新目标系统所在行：
  - 如果已运行 design-review 且 verdict 为 APPROVED：Status → "Approved"
  - 如果已运行 design-review 且 verdict 为 NEEDS REVISION：Status → "In Review"
  - 如果跳过 design-review：Status → "Designed"（待评审）
  - 如果用户选择了 "我先自己审查"：Status → "Designed"
  - Design Doc：链接到 `design/gdd/[system-name].md`
- 更新进度追踪器计数

问： "我可以更新 `design/gdd/systems-index.md` 吗？"

### 5d：更新会话状态

使用以下内容更新 `production/session-state/active.md`：
- Task: [system-name] GDD
- Status: 完成（如果运行了 design-review，则为 In Review）
- File: design/gdd/[system-name].md
- Sections: 8/8 已写
- Next: [按设计顺序建议下一个系统]

### 5e：建议下一步

使用 `AskUserQuestion`：
- "接下来做什么？"
  - 选项：
    - "设计下一个系统（[next-in-order]）" — 如果还有未设计系统
    - "修复评审发现的问题" — 如果 design-review 标出了问题
    - "本次会话到此为止"
    - "运行 `/gate-check`" — 如果已经设计了足够的 MVP 系统

---

## 6. 专家 Agent 路由

此 skill 会将领域专业知识委派给专家 agent。主会话负责整体流程；agents 提供专家内容。

| 系统类别 | 主 Agent | 支持 Agent(s) |
|----------------|---------------|----------------|
| 战斗、伤害、生命值 | `game-designer` | `systems-designer`（公式）, `ai-programmer`（敌人 AI） |
| 经济、掉落、制作 | `economy-designer` | `systems-designer`（曲线）, `game-designer`（循环） |
| 进程、XP、技能 | `game-designer` | `systems-designer`（曲线）, `economy-designer`（消耗） |
| 对话、任务、传说 | `game-designer` | `narrative-director`（故事）, `writer`（内容） |
| UI 系统（HUD、菜单） | `game-designer` | `ux-designer`（流程）, `ui-programmer`（可行性） |
| 音频系统 | `game-designer` | `audio-director`（方向）, `sound-designer`（规格） |
| AI、路径规划、行为 | `game-designer` | `ai-programmer`（实现）, `systems-designer`（评分） |
| 关卡/世界系统 | `game-designer` | `level-designer`（空间）, `world-builder`（设定） |
| 镜头、输入、控制 | `game-designer` | `ux-designer`（手感）, `gameplay-programmer`（可行性） |

**使用 Task tool 委派时**：
- 提供：系统名称、游戏概念摘要、依赖 GDD 摘要、正在处理的具体
  章节，以及需要专家输入的具体问题
- agent 返回分析/建议给主会话
- 主会话通过 `AskUserQuestion` 将 agent 的输出呈现给用户
- 用户做决定；主会话写入文件
- agents 不直接写文件——主会话拥有所有文件写入权

---

## 7. 恢复与续写

如果会话中断（压缩、崩溃、新会话）：

1. 读取 `production/session-state/active.md` — 它记录当前系统以及
   已完成的章节
2. 读取 `design/gdd/[system-name].md` — 有真实内容的章节视为完成；
   仍为 `[待设计]` 的章节仍需继续
3. 从下一个未完成章节继续——无需重新讨论已完成章节

这就是增量写入重要的原因：每个已批准章节都能在中断后保留。

---

## 协作协议

此 skill 在每一步都遵循协作式设计原则：

1. **问题 -> 选项 -> 决策 -> 草案 -> 批准** 适用于每个章节
2. 在每个决策点都使用 `AskUserQuestion`（Explain -> Capture 模式）：
   - 第 2 阶段："准备开始，还是需要更多上下文？"
   - 第 3 阶段："我可以创建骨架吗？"
   - 第 4 阶段（每个章节）：设计问题、方案选项、草案批准
   - 第 5 阶段："运行 design review 吗？更新系统索引吗？下一步是什么？"
3. 在创建骨架和每次章节写入前都问 "我可以写入 [filepath] 吗？"
4. **增量写入**：每个章节在批准后立即写入文件
5. **会话状态更新**：每次章节写入后更新
6. **交叉引用**：每个章节都检查现有 GDD 是否存在冲突
7. **专家路由**：复杂章节会获得专家 agent 输入，并呈现给
   用户做决定——绝不悄悄写入

**绝不要** 一次性自动生成完整 GDD 并把它当成既成事实。
**绝不要** 在未获得用户批准前写入任何章节。
**绝不要** 在未标记冲突的情况下与已有批准 GDD 冲突。
**务必** 展示决策来源（依赖 GDD、支柱、用户选择）。