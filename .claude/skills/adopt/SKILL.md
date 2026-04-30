---
name: adopt
description: "旧项目接入——审计现有项目工件是否符合模板格式要求（不仅仅是是否存在），按影响对缺口分类，并生成编号迁移计划。在加入进行中的项目或从旧版模板升级时运行此技能。不同于 /project-stage-detect（它检查现有什么）——这里检查的是现有内容是否真的能与模板的技能一起工作。"
argument-hint: "[focus: full | gdds | adrs | stories | infra]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, AskUserQuestion
context: fork
agent: technical-director
---

# Adopt — 旧项目模板接入

这个技能会审计现有项目的工件是否符合模板技能流水线的**格式合规性**，然后生成一份按优先级排序的迁移计划。

**这不是 `/project-stage-detect`。**
`/project-stage-detect` 的答案是：*有什么？*
`/adopt` 的答案是：*现有内容是否真的能与模板的技能一起工作？*

一个项目可以有 GDD、ADR 和故事——如果这些工件的内部格式不对，任何对格式敏感的技能仍然会静默失败或产生错误结果。

**输出：** `docs/adoption-plan-[date].md` —— 持久化、可检查的迁移计划。

**参数模式：**

**审计模式：** `$ARGUMENTS[0]`（留空 = `full`）

- **无参数 / `full`**：完整审计 —— 所有工件类型
- **`gdds`**：仅 GDD 格式合规性
- **`adrs`**：仅 ADR 格式合规性
- **`stories`**：仅故事格式合规性
- **`infra`**：仅基础设施工件缺口（registry、manifest、sprint-status、stage.txt）

---

## 阶段 1：检测项目状态

在展示任何内容之前先默读。

### 存在性检查
- `production/stage.txt` — 如果存在，则读取它（权威阶段）
- `design/gdd/game-concept.md` — 概念存在？
- `design/gdd/systems-index.md` — 系统索引存在？
- 统计 GDD 文件：`design/gdd/*.md`（排除 game-concept.md 和 systems-index.md）
- 统计 ADR 文件：`docs/architecture/adr-*.md`
- 统计故事文件：`production/epics/**/*.md`（排除 EPIC.md）
- `.claude/docs/technical-preferences.md` — 引擎已配置？
- `docs/engine-reference/` — 引擎参考文档是否存在？

### 推断阶段（如果没有 stage.txt）
使用与 `/project-stage-detect` 相同的启发式：
- `src/` 中有 10+ 个源文件 → `Production`
- `production/epics/` 中有故事 → `Pre-Production`
- ADR 存在 → `Technical Setup`
- `systems-index.md` 存在 → `Systems Design`
- `game-concept.md` 存在 → `Concept`
- 什么都没有 → `Fresh`（不是旧项目——建议运行 `/start`）

如果项目看起来是全新的（完全没有工件），就停止：
> "这看起来是一个全新的项目，没有现有工件。请改用 `/start` —— `/adopt` 适用于已经有工作需要迁移的项目。"

报告："检测到的阶段：[phase]。发现：[N] 个 GDD、[M] 个 ADR、[P] 个故事。"

---

## 阶段 2：格式审计

针对作用范围内的每一种工件类型（基于参数模式），不仅检查文件是否存在，还要检查它是否包含模板要求的内部结构。

### 2a：GDD 格式审计

对于找到的每个 GDD 文件，扫描标题，检查 8 个必需部分：

| 必需部分 | 要查找的标题模式 |
|---|---|
| Overview | `## Overview` |
| Player Fantasy | `## Player Fantasy` |
| Detailed Rules / Design | `## Detailed` or `## Core Rules` or `## Detailed Design` |
| Formulas | `## Formulas` or `## Formula` |
| Edge Cases | `## Edge Cases` |
| Dependencies | `## Dependencies` or `## Depends` |
| Tuning Knobs | `## Tuning` |
| Acceptance Criteria | `## Acceptance` |

对于每个 GDD，记录：
- 哪些部分存在
- 哪些部分缺失
- 已有部分中是否有实际内容，还是只有占位文本（`[To be designed]` 或等效内容）

另外检查：每个 GDD 的头部块中是否有 `**Status**:` 字段？
有效值：`In Design`, `Designed`, `In Review`, `Approved`, `Needs Revision`。

### 2b：ADR 格式审计

对于找到的每个 ADR 文件，检查以下关键部分：

| 部分 | 缺失时的影响 |
|---|---|
| `## Status` | **BLOCKING** — `/story-readiness` 的 ADR 状态检查会静默通过所有内容 |
| `## ADR Dependencies` | HIGH — `/architecture-review` 中的依赖顺序会失效 |
| `## Engine Compatibility` | HIGH — 截断后的 API 风险未知 |
| `## GDD Requirements Addressed` | MEDIUM — 可追溯矩阵会丢失覆盖 |
| `## Performance Implications` | LOW — 不属于流水线关键路径 |

对于每个 ADR，记录：哪些部分存在、哪些部分缺失；如果 `Status` 部分存在，还要记录当前 Status 值。

### 2c：systems-index.md 格式审计

如果 `design/gdd/systems-index.md` 存在：

1. **带括号的状态值** — 使用 Grep 查找任何 Status 单元格中包含括号：`"Needs Revision ("`, `"In Progress ("` 等。这些会破坏 `/gate-check`、`/create-stories` 和 `/architecture-review` 中的精确字符串匹配。**BLOCKING。**

2. **有效状态值** — 检查 Status 列值是否仅来自：
   `Not Started`, `In Progress`, `In Review`, `Designed`, `Approved`, `Needs Revision`
   标记任何无法识别的值。

3. **列结构** — 检查表格至少包含：System name、Layer、Priority、Status 列。缺失列会降低技能功能性。

### 2d：故事格式审计

对于找到的每个故事文件：

- **`Manifest Version:` 字段** — 故事头部中是否存在？（LOW — 如果缺失则自动通过）
- **TR-ID 引用** — 故事是否包含 `TR-[a-z]+-[0-9]+` 模式？（MEDIUM — 没有陈旧性跟踪）
- **ADR 引用** — 故事是否至少引用了一个 ADR？（检查 `ADR-` 模式）
- **Status 字段** — 是否存在且可读？
- **Acceptance criteria** — 故事是否有复选框列表（`- [ ]`）？

### 2e：基础设施审计

| 工件 | 路径 | 缺失时的影响 |
|---|---|---|
| TR 注册表 | `docs/architecture/tr-registry.yaml` | HIGH — 没有稳定的需求 ID |
| 控制清单 | `docs/architecture/control-manifest.md` | HIGH — 故事没有层级规则 |
| Manifest Version 版本戳 | 在 manifest 头部：`Manifest Version:` | MEDIUM — 陈旧性检查失效 |
| Sprint 状态 | `production/sprint-status.yaml` | MEDIUM — `/sprint-status` 回退到 markdown |
| 阶段文件 | `production/stage.txt` | MEDIUM — 阶段自动检测不可靠 |
| 引擎参考 | `docs/engine-reference/[engine]/VERSION.md` | HIGH — ADR 的引擎检查会失效 |
| 架构可追溯性 | `docs/architecture/architecture-traceability.md` | MEDIUM — 没有持久化矩阵 |

### 2f：技术偏好审计

读取 `.claude/docs/technical-preferences.md`。检查每个字段是否为 `[TO BE CONFIGURED]`：
- Engine, Language, Rendering, Physics → 如果未配置则为 HIGH（ADR 技能会失效）
- 命名约定 → MEDIUM
- 性能预算 → MEDIUM
- Forbidden Patterns, Allowed Libraries → LOW（按设计初始为空）

---

## 阶段 3：归类并排序缺口

将所有审计中发现的每个缺口组织到四个严重级别中：

**BLOCKING** — 现在就会导致模板技能静默地产生错误结果。
示例：ADR 缺少 Status 字段、systems-index 中带括号的状态值、存在 ADR 时引擎未配置。

**HIGH** — 会导致故事生成时缺少安全检查，或基础设施引导失败。
示例：ADR 缺少 Engine Compatibility、GDD 缺少 Acceptance Criteria（无法据此生成故事）、缺少 tr-registry.yaml。

**MEDIUM** — 会降低质量和流水线跟踪，但不会破坏功能。
示例：GDD 缺少 Tuning Knobs 或 Formulas 部分、故事缺少 TR-ID、缺少 sprint-status.yaml。

**LOW** — 回溯性改进，锦上添花但不紧急。
示例：故事缺少 Manifest Version 戳、GDD 缺少 Open Questions 部分。

按每个级别统计总数。如果 BLOCKING 和 HIGH 缺口都为零：报告该项目与模板兼容，只剩建议性改进。

---

## 阶段 4：构建迁移计划

制定一个按顺序编号的行动计划。排序规则：
1. 先处理 BLOCKING 缺口（必须在任何流水线技能能够可靠运行之前修复）
2. 然后处理 HIGH 缺口，基础设施优先于 GDD/ADR 内容（初始化需要正确的格式）
3. MEDIUM 缺口按顺序排列：先 GDD 缺口，再 ADR 缺口，再故事缺口（故事依赖 GDD 和 ADR）
4. 最后处理 LOW 缺口

对于每个缺口，生成一条计划项，包含：
- 清晰的问题陈述（一句话，不要术语）
- 如果有对应技能，则给出精确修复命令
- 如果需要直接编辑，则给出手动步骤
- 时间估计（粗略：5 分钟 / 30 分钟 / 1 次会话）
- 用于跟踪的复选框 `- [ ]`

**特殊情况——systems-index.md 中带括号的状态值：**
如果存在，这总是第一项。显示需要更改的确切值以及确切的替换文本。在写入计划之前，先提供立即修复此项的选项。

**特殊情况——缺少 Status 字段的 ADR：**
对于每个受影响的 ADR，修复方式是：
`/architecture-decision retrofit docs/architecture/adr-[NNNN]-[slug].md`
将每个 ADR 列为单独的可勾选项。

**特殊情况——缺少部分的 GDD：**
对于每个受影响的 GDD，列出缺少哪些部分以及修复方式：
`/design-system retrofit design/gdd/[filename].md`

**基础设施引导顺序**——始终按以下顺序出现：
1. 先修复 ADR 格式（registry 依赖于读取 ADR 的 Status 字段）
2. 运行 `/architecture-review` → 引导生成 tr-registry.yaml
3. 运行 `/create-control-manifest` → 创建带版本戳的 manifest
4. 运行 `/sprint-plan update` → 创建 sprint-status.yaml
5. 运行 `/gate-check [phase]` → 权威地写入 stage.txt

**现有故事**——明确说明：
> "现有故事继续与所有模板技能一起工作——当字段缺失时，所有新的格式检查都会自动通过。它们在重新生成之前不会获得 TR-ID 陈旧性跟踪或 Manifest Version 检查的好处。这是有意为之：不要重新生成已经在进行中的故事。"

---

## 阶段 5：呈现摘要并询问是否写入

在写入之前，先给出一个简洁摘要：

```markdown
## 接入审计摘要
检测到的阶段：[phase]
引擎：[已配置 / 未配置]
已审计 GDD：[N] ([X] 个完全合规，[Y] 个有缺口)
已审计 ADR：[N] ([X] 个完全合规，[Y] 个有缺口)
已审计故事：[N]

缺口统计：
  BLOCKING: [N] — 没有这些修复，模板技能会失效
  HIGH:     [N] — 不安全运行 /create-stories 或 /story-readiness
  MEDIUM:   [N] — 质量下降
  LOW:      [N] — 可选改进

预计修复：[X 个 BLOCKING 项 × ~Y 分钟/项 = 约 Z 小时]
```

询问："我可以将完整迁移计划写入 `docs/adoption-plan-[date].md` 吗？"

---

## 阶段 6：写入接入计划

如果获得批准，则写入 `docs/adoption-plan-[date].md`，结构如下：

```markdown
# 接入计划

> **生成日期**: [date]
> **项目阶段**: [phase]
> **引擎**: [name + version, or "未配置"]
> **模板版本**: v0.4.0+

按顺序完成这些步骤。每完成一项就勾选它。
随时重新运行 `/adopt` 以检查剩余缺口。

---

## 第 1 步：修复 BLOCKING 缺口

[每个 BLOCKING 缺口一个子节，包含问题、修复命令、时间估计、复选框]

---

## 第 2 步：修复 HIGH 优先级缺口

[每个 HIGH 缺口一个子节]

---

## 第 3 步：初始化基础设施

### 3a. 注册现有需求（创建 tr-registry.yaml）
运行 `/architecture-review`——即使 ADR 已经存在，这次运行也会根据现有 GDD 和 ADR 引导生成 TR 注册表。
**时间**：1 次会话（对于大型代码库，审查可能会很长）
- [ ] tr-registry.yaml 已创建

### 3b. 创建控制清单
运行 `/create-control-manifest`
**时间**：30 分钟
- [ ] docs/architecture/control-manifest.md 已创建

### 3c. 创建迭代跟踪文件
运行 `/sprint-plan update`
**时间**：5 分钟（如果 sprint plan 已经以 markdown 形式存在）
- [ ] production/sprint-status.yaml 已创建

### 3d. 设置权威项目阶段
运行 `/gate-check [current-phase]`
**时间**：5 分钟
- [ ] production/stage.txt 已写入

---

## 第 4 步：修复 MEDIUM 优先级缺口

[每个 MEDIUM 缺口一个子节]

---

## 第 5 步：可选改进

[每个 LOW 缺口一个子节]

---

## 现有故事的预期

现有故事继续与所有模板技能一起工作。新的格式检查（TR-ID 验证、Manifest Version 陈旧性）在字段缺失时会自动通过——所以不会破坏任何东西。它们在重新生成之前不会从陈旧性跟踪中受益。不要重新生成正在进行中或已完成的故事。

---

## 再运行

在完成第 3 步后再次运行 `/adopt`，以验证所有 BLOCKING 和 HIGH 缺口都已解决。新的运行会反映项目当前状态。
```

---

## 阶段 7：提出首个行动

写完计划后，不要就此停下。选择单个最高优先级缺口，并立即提出处理它：

如果 systems-index.md 中有带括号的状态值：
> "最紧急的修复是 systems-index.md 的状态值——这会立刻破坏多个技能。我可以在 2 分钟内就地修复这些内容。要我现在编辑文件吗？"

如果 ADR 缺少 Status 字段：
> "最紧急的修复是为你的 ADR 添加 Status 字段。我要不要先从 `docs/architecture/adr-0001.md` 开始，使用 `/architecture-decision retrofit`？"

如果 GDD 缺少 Acceptance Criteria：
> "最重要的 GDD 缺口是缺少 Acceptance Criteria——没有它们，`/create-stories` 无法生成故事。我要不要先从 `design/gdd/[highest-priority-system].md` 开始，使用 `/design-system retrofit`？"

使用 `AskUserQuestion`：
- "你现在想做什么？"
  - 选项："立即修复[最紧急的缺口]"，"先查看完整计划"，"我会自己按计划推进"，"运行 `/project-stage-detect` 获取更广上下文"

---

## 协作协议

1. **先默读**——在展示任何内容之前完成完整审计
2. **先展示摘要**——在询问是否写入之前，让用户先看到范围
3. **写入前先询问**——在创建接入计划文件之前始终确认
4. **提供建议，不要强迫**——该计划只是建议；由用户决定修复什么以及何时修复
5. **一次只做一件事**——在交出计划后，只提出一个具体的下一步，而不是同时给出六件事
6. **绝不重新生成现有工件**——只填补现有内容中的缺口；不要重写已经有内容的 GDD、ADR 或故事