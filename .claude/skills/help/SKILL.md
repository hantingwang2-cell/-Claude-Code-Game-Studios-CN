---
name: help
description: "分析已完成的内容和用户的问题，并提供下一步建议。如果用户说“下一步该做什么”或“我现在该做什么”，或者他们卡住了、不知道该做什么，就使用它"
argument-hint: "[可选：你刚完成的内容，例如 '刚刚完成 design-review' 或 '卡在 ADRs 上']"
user-invocable: true
allowed-tools: Read, Glob, Grep
context: |
  !echo "=== 现场项目状态 ===" && echo "阶段：$(cat production/stage.txt 2>/dev/null | tr -d '[:space:]' || echo '未设置')" && echo "最新冲刺：$(ls -t production/sprints/*.md 2>/dev/null | head -1 || echo '无')" && echo "会话状态：$(head -5 production/session-state/active.md 2>/dev/null || echo '无')"
model: haiku
---

# 工作室帮助：我接下来做什么？

此技能为只读：它只报告发现，不会写入任何文件。

此技能会准确判断你在游戏开发流程中的位置，并告诉你接下来该做什么。它是**轻量级**的，不是完整审计。要进行完整的缺口分析，请使用 `/project-stage-detect`。

---

## 第 1 步：读取目录

读取 `.claude/docs/workflow-catalog.yaml`。这是所有阶段、其步骤（按顺序）、每个步骤是必需还是可选，以及用于判断完成的工件 glob 模式的权威列表。

---

## 第 2 步：确定当前阶段

按以下顺序检查：

1. **读取 `production/stage.txt`**：如果它存在且有内容，这就是权威阶段名称。将其映射到目录中的阶段键：
   - "Concept" → `concept`
   - "Systems Design" → `systems-design`
   - "Technical Setup" → `technical-setup`
   - "Pre-Production" → `pre-production`
   - "Production" → `production`
   - "Polish" → `polish`
   - "Release" → `release`

2. **如果 stage.txt 缺失**，则根据工件推断阶段（以最靠后的匹配为准）：
   - `src/` 有 10+ 个源文件 → `production`
   - `production/stories/*.md` 存在 → `pre-production`
   - `docs/architecture/adr-*.md` 存在 → `technical-setup`
   - `design/gdd/systems-index.md` 存在 → `systems-design`
   - `design/gdd/game-concept.md` 存在 → `concept`
   - 没有任何内容 → `concept`（新项目）

---

## 第 3 步：读取会话上下文

如果 `production/session-state/active.md` 存在，就读取它。提取：
- 最近处理的内容
- 任何进行中的任务或未解决的问题
- STATUS 块中的当前 epic/feature/task（如果有）

这会告诉你用户刚刚完成了什么，或者卡在什么地方。用它来个性化输出。

---

## 第 4 步：检查当前阶段的步骤完成情况

对当前阶段中的每个步骤（来自目录）：

### 基于工件的检查

如果步骤有 `artifact.glob`：
- 使用 Glob 检查是否存在匹配该模式的文件
- 如果指定了 `min_count`，请验证至少有那么多文件匹配
- 如果指定了 `artifact.pattern`，请使用 Grep 验证该模式存在于匹配到的文件中
- **完成** = 已满足工件条件
- **未完成** = 缺少工件或未找到模式

如果步骤有 `artifact.note`（没有 glob）：
- 标记为 **MANUAL**：无法自动检测，将询问用户

如果步骤没有 `artifact` 字段：
- 标记为 **UNKNOWN**：完成情况无法跟踪（例如可重复执行的实现工作）

### 特殊情况：production 阶段，读取 `sprint-status.yaml`

当当前阶段是 `production` 时，在进行任何基于 glob 的故事检查之前，先检查 `production/sprint-status.yaml`。如果它存在，就直接读取：

- `status: in-progress` 的故事 → 显示为“当前进行中”
- `status: ready-for-dev` 的故事 → 显示为“下一步”
- `status: done` 的故事 → 视为完成
- `status: blocked` 的故事 → 通过 `blocker` 字段显示为阻塞项

这样可以在不扫描 Markdown 的情况下提供精确的逐故事状态。跳过 `implement` 和 `story-done` 步骤的 glob 工件检查，YAML 才是权威来源。

### 特殊情况：`repeatable: true`（非 production）

对于 production 之外的可重复步骤（例如 “System GDDs”），工件检查只能告诉你是否已经做过*任何*工作，而不是是否已完成。请以不同方式标记这些步骤：先显示已检测到的内容，然后注明它可能仍在进行中。

---

## 第 5 步：确定当前位置并识别下一步

根据完成数据，确定：

1. **最后确认已完成的步骤**：最远的已完成必需步骤
2. **当前阻塞项**：第一个未完成的必需步骤（这就是用户下一步必须做的）
3. **可选步骤**：可以在阻塞项之前或同时完成的其他可选步骤
4. **后续必需步骤**：当前阻塞项之后的必需步骤（显示为“即将到来”，以便用户提前规划）

如果用户提供了参数（例如 “刚刚完成 design-review”），即使工件检查不明确，也要据此跳过他们提到的步骤。

---

## 第 6 步：检查进行中的工作

如果 `active.md` 显示有进行中的任务或 epic：
- 将其显著显示在顶部：“看起来你一直在处理 [X]”
- 建议继续处理，或者确认它是否已完成

---

## 第 7 步：呈现输出

保持**简短直接**。这只是快速指引，不是报告。

```
## 你所在的位置：[Phase Label]

**进行中：** [来自 active.md，如有]

### ✓ 已完成
- [completed step name]
- [completed step name]

### → 下一步（必需）
**[Step name]** - [description]
命令：`[/command]`

### ~ 其他可用（可选）
- **[Step name]** - [description] → `/command`
- **[Step name]** - [description] → `/command`

### 之后的下一步
- [Next required step name] (`/command`)
- [Next required step name] (`/command`)

---
即将接近 **[next phase]** 门槛 → 准备好时运行 `/gate-check`。
```

**格式规则：**
- `✓` 表示已确认完成
- `→` 表示当前必需的下一步（仅一个，即第一个阻塞项）
- `~` 表示当前可用的可选步骤
- 命令应以内联反引号代码显示
- 如果某个步骤没有命令（例如 “Implement Stories”），请说明应该怎么做，而不是显示斜杠命令
- 对于 MANUAL 步骤，请询问用户：“我无法判断 [step] 是否完成。它已经完成了吗？”

结论：**COMPLETE**，已识别下一步。

---

## 第 8 步：门槛提醒（如果接近）

在当前阶段的步骤之后，检查用户是否可能正接近一个门槛：
- 如果当前阶段的所有必需步骤都已完成（或几乎完成），添加：“你已经接近 **[Current] → [Next]** 门槛。准备好时运行 `/gate-check`。”
- 如果还剩多个必需步骤，就跳过门槛提醒，这时还不相关。

---

## 第 9 步：升级路径

在给出建议后，如果用户看起来卡住了或困惑，就添加：

```
---
需要更多细节？
- `/project-stage-detect` - 列出所有缺失工件的完整缺口分析
- `/gate-check` - 针对下一阶段的正式就绪检查
- `/start` - 从头重新校准方向
```

只有在用户的输入表明存在困惑时才显示这一段（例如 “我不知道”、“卡住了”、“迷路了”、“不确定”）。对于简单的“下一步是什么？”查询，不要显示它。

---

## 协作协议

- **永远不要自动运行下一个技能。** 只推荐它，让用户自行调用。
- **询问 MANUAL 步骤**，不要擅自假定已完成或未完成。
- **匹配用户的语气**，如果他们听起来很紧张（例如 “我完全迷路了”），就给出安抚，并只提供一个动作，不要给六个选项。
- **一个主要建议**，用户离开时应该只知道下一步要做的一件事。可选步骤和“之后的下一步”只是次要上下文。