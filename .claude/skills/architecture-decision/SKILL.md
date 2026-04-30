---
name: architecture-decision
description: "创建一份架构决策记录（ADR），记录一项重要技术决策、其上下文、考虑过的替代方案以及后果。每一项重大的技术选择都应有一份 ADR。"
argument-hint: "[title] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Task, AskUserQuestion
---

当此技能被调用时：

## 0. 解析参数 — 检测 Retrofit 模式

提取 `--review [full|lean|solo]`（如果存在），并将其存储为本次运行的 review mode 覆盖项（参见 `.claude/docs/director-gates.md`）。

**如果参数以 `retrofit` 开头，后跟一个文件路径**
（例如：`/architecture-decision retrofit docs/architecture/adr-0001-event-system.md`）：

进入 **retrofit 模式**：

1. 完整读取现有 ADR 文件。
2. 通过扫描标题识别已存在的模板章节：
   - `## Status` — **若缺失则阻断**：`/story-readiness` 无法检查 ADR 接受状态
   - `## ADR Dependencies` — 高风险：依赖顺序会失效
   - `## Engine Compatibility` — 高风险：cutoff 之后的风险未知
   - `## GDD Requirements Addressed` — 中风险：可追溯性丢失
3. 向用户展示：
   ```
   ## Retrofit: [ADR title]
   File: [path]

   Sections already present (will not be touched):
   ✓ Status: [current value, or "MISSING — will add"]
   ✓ [section]

   Missing sections to add:
   ✗ Status — BLOCKING (stories cannot validate ADR acceptance without this)
   ✗ ADR Dependencies — HIGH
   ✗ Engine Compatibility — HIGH
   ```
4. 询问：`是否要添加这 [N] 个缺失章节？我不会修改任何现有内容。`
5. 如果同意：
   - 对于 **Status**：询问用户 — `此决策的当前状态是什么？`
     选项：`Proposed`、`Accepted`、`Deprecated`、`Superseded by ADR-XXXX`
   - 对于 **ADR Dependencies**：询问 — `此决策是否依赖任何其他 ADR？
     它是否启用或阻塞任何其他 ADR 或 epic？` 每个字段都接受 `None`。
   - 对于 **Engine Compatibility**：读取引擎参考文档（与下面 Step 0 相同）
     并请用户确认域。然后用已验证的数据生成表格。
   - 对于 **GDD Requirements Addressed**：询问 — `哪些 GDD 系统促成了此决策？
     每个系统中的哪项具体需求由这份 ADR 处理？`
   - 使用 Edit 工具将每个缺失章节追加到 ADR 文件中。
   - **绝不修改任何现有章节。** 只能追加或填充缺失部分。
6. 在添加完所有缺失章节后，如果 ADR 的 `## Date` 字段缺失，则更新它。
7. 建议：`运行 /architecture-review 重新验证覆盖范围，因为这份 ADR 现在已有 Status 和 Dependencies 字段。`

如果不是 retrofit 模式，则继续执行下面的 Step 0（正常 ADR 编写）。

**无参数保护**：如果未提供参数（title 为空），在运行 Phase 0 之前先询问：

> `你要记录哪项技术决策？请提供一个简短标题
> （例如，`event-system-architecture`、`physics-engine-choice`）。`

使用用户的回复作为 title，然后继续执行 Step 0。

---

## 0. 加载引擎上下文（始终优先）

在做任何其他事情之前，先建立引擎环境：

1. 读取 `docs/engine-reference/[engine]/VERSION.md` 以获取：
   - 引擎名称和版本
   - LLM 知识截止日期
   - 截止后版本风险等级（LOW / MEDIUM / HIGH）

2. 从标题或用户描述中识别此次架构决策的 **domain**。常见 domain：Physics、Rendering、UI、Audio、Navigation、Animation、Networking、Core、Input、Scripting。

3. 读取对应的模块参考（如果存在）：
   `docs/engine-reference/[engine]/modules/[domain].md`

4. 读取 `docs/engine-reference/[engine]/breaking-changes.md` — 标记相关 domain 中任何晚于 LLM 训练截止时间的变更。

5. 读取 `docs/engine-reference/[engine]/deprecated-apis.md` — 标记相关 domain 中不应使用的 API。

6. 在继续之前，如果该 domain 具有 MEDIUM 或 HIGH 风险，则**显示知识缺口警告**：

   ```
   ⚠️  ENGINE KNOWLEDGE GAP WARNING
   Engine: [name + version]
   Domain: [domain]
   Risk Level: HIGH — This version is post-LLM-cutoff.

   Key changes verified from engine-reference docs:
   - [Change 1 relevant to this domain]
   - [Change 2]

   This ADR will be cross-referenced against the engine reference library.
   Proceed with verified information only — do NOT rely solely on training data.
   ```

   如果尚未配置任何引擎，请提示：`未配置引擎。请先运行 /setup-engine，或告诉我你正在使用哪个引擎。`

---

## 1. 确定下一份 ADR 编号

扫描 `docs/architecture/` 中现有 ADR，以找到下一个编号。

---

## 2. 收集上下文

读取相关代码、现有 ADR，以及 `design/gdd/` 中相关的 GDD。

### 2a：架构注册表检查（阻断门禁）

读取 `docs/registry/architecture.yaml`。提取与此 ADR 的 domain 和决策相关的条目（按系统名称、domain 关键词或正在触及的状态 grep）。

在协作设计开始之前，将任何相关立场作为锁定约束展示给用户：

```
## Existing Architectural Stances (must not contradict)

State Ownership:
  player_health → owned by health-system (ADR-0001)
  Interface: HealthComponent.current_health (read-only float)
  → If this ADR reads or writes player health, it must use this interface.

Interface Contracts:
  damage_delivery → signal pattern (ADR-0003)
  Signal: damage_dealt(amount, target, is_crit)
  → If this ADR delivers or receives damage events, it must use this signal.

Forbidden Patterns:
  ✗ autoload_singleton_coupling (ADR-0001)
  ✗ direct_cross_system_state_write (ADR-0000)
  → The proposed approach must not use these patterns.
```

如果用户提出的决策会与任何已注册立场冲突，立即提示冲突：

> `⚠️ Conflict: This ADR proposes [X], but ADR-[NNNN] established that [Y] is
> the accepted pattern for this purpose. Proceeding without resolving this will
> produce contradictory ADRs and inconsistent stories.
> Options: (1) Align with the existing stance, (2) Supersede ADR-[NNNN] with
> an explicit replacement, (3) Explain why this case is an exception.`

在冲突得到解决或被明确接受为有意例外之前，不要继续到 Step 3（协作设计）。

---

## 3. 协作引导决策

如果仅凭标题不足以说明问题，就提出澄清问题。对每个主要章节，在起草之前先给出 2-4 个选项，并说明优缺点。不要在关键决策确认前生成 ADR。

要问的关键问题：
- 我们要解决什么问题？如果现在不做这个决定，会坏掉什么？
- 有哪些约束适用（引擎版本、平台、性能预算）？
- 你已经考虑过哪些替代方案？
- 此决策依赖哪些截止后引擎特性（如果有）？
- **哪些 GDD 系统促成了此决策？** 对每个系统而言，没有这项架构决策就无法满足哪项具体需求（规则、公式、性能约束、集成点）？

如果这是基础性决策（没有 GDD 直接驱动它），则询问：
- 这项决策会约束或启用哪些 GDD 系统？

这种 GDD 关联会成为 ADR 中强制的 `GDD Requirements Addressed` 章节。不要跳过它。

**这份 ADR 是否有顺序约束？** 询问：
- 此决策是否依赖任何尚未 Accepted 的其他 ADR？（如果是，那么在那一份解决之前，此 ADR 无法安全实施。）
- 接受此 ADR 是否会解锁或解除阻塞其他待决决策？
- 此 ADR 是否会阻塞任何特定 epic 或 story 的启动？

将答案记录到 **ADR Dependencies** 章节中。如果没有顺序约束，则每个字段写 `None`。

---

## 4. 生成 ADR

按照此格式：

```markdown
# ADR-[NNNN]: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-XXXX]

## Date
[Date of decision]

## Engine Compatibility

| Field | Value |
|-------|-------|
| **Engine** | [e.g. Godot 4.6] |
| **Domain** | [Physics / Rendering / UI / Audio / Navigation / Animation / Networking / Core / Input] |
| **Knowledge Risk** | [LOW / MEDIUM / HIGH — from VERSION.md] |
| **References Consulted** | [List engine-reference docs read, e.g. `docs/engine-reference/godot/modules/physics.md`] |
| **Post-Cutoff APIs Used** | [Any APIs from post-LLM-cutoff versions this decision depends on, or "None"] |
| **Verification Required** | [Specific behaviours to test before shipping, or "None"] |

## ADR Dependencies

| Field | Value |
|-------|-------|
| **Depends On** | [ADR-NNNN (must be Accepted before this can be implemented), or "None"] |
| **Enables** | [ADR-NNNN (this ADR unlocks that decision), or "None"] |
| **Blocks** | [Epic/Story name — cannot start until this ADR is Accepted, or "None"] |
| **Ordering Note** | [Any sequencing constraint that isn't captured above] |

## Context

### Problem Statement
[What problem are we solving? Why does this decision need to be made now?]

### Constraints
- [Technical constraints]
- [Timeline constraints]
- [Resource constraints]
- [Compatibility requirements]

### Requirements
- [Must support X]
- [Must perform within Y budget]
- [Must integrate with Z]

## Decision

[The specific technical decision made, described in enough detail for someone
to implement it.]

### Architecture Diagram
[ASCII diagram or description of the system architecture this creates]

### Key Interfaces
[API contracts or interface definitions this decision creates]

## Alternatives Considered

### Alternative 1: [Name]
- **Description**: [How this would work]
- **Pros**: [Advantages]
- **Cons**: [Disadvantages]
- **Rejection Reason**: [Why this was not chosen]

### Alternative 2: [Name]
- **Description**: [How this would work]
- **Pros**: [Advantages]
- **Cons**: [Disadvantages]
- **Rejection Reason**: [Why this was not chosen]

## Consequences

### Positive
- [Good outcomes of this decision]

### Negative
- [Trade-offs and costs accepted]

### Risks
- [Things that could go wrong]
- [Mitigation for each risk]

## GDD Requirements Addressed

| GDD System | Requirement | How This ADR Addresses It |
|------------|-------------|--------------------------|
| [system-name].md | [specific rule, formula, or performance constraint from that GDD] | [how this decision satisfies it] |

## Performance Implications
- **CPU**: [Expected impact]
- **Memory**: [Expected impact]
- **Load Time**: [Expected impact]
- **Network**: [Expected impact, if applicable]

## Migration Plan
[If this changes existing code, how do we get from here to there?]

## Validation Criteria
[How will we know this decision was correct? What metrics or tests?]

## Related Decisions
- [Links to related ADRs]
- [Links to related design documents]
```

4.5. **引擎专家验证** — 在保存之前，通过 Task 生成 **primary engine specialist** 来验证草拟的 ADR：
   - 读取 `.claude/docs/technical-preferences.md` 中的 `Engine Specialists` 章节以获取 primary specialist
   - 如果尚未配置引擎（`[TO BE CONFIGURED]`），则跳过此步骤
   - 以 ADR 的 `Engine Compatibility` 章节、`Decision` 章节、`Key Interfaces`，以及引擎参考文档路径作为输入来生成 `subagent_type: [primary specialist]`。要求其：
     1. 确认该方案对于固定引擎版本是否符合惯用写法
     2. 标记任何已在训练截止后弃用或变更的 API 或模式
     3. 识别当前 ADR 草案中未覆盖的引擎特定风险或坑点
   - 如果该 specialist 识别出**阻断性问题**（错误的 API、已弃用的方法、与引擎版本不兼容）：修订 `Decision` 和 `Engine Compatibility` 章节，然后在继续前与用户确认这些更改
   - 如果该 specialist 只发现**小问题**：将其纳入 ADR 的 `Risks` 小节

4.6. **技术总监战略评审** — 在引擎专家验证之后，使用 gate **TD-ADR**（`.claude/docs/director-gates.md`）通过 Task 生成 `technical-director`：
   - 传入：ADR 文件路径（或草案内容）、引擎版本、domain、同一 domain 中任何现有 ADR
   - TD 验证架构一致性（此决策是否与整个系统一致？）——这与引擎专家的 API 级检查不同
   - 如果返回 CONCERNS 或 REJECT：在继续前修订 `Decision` 或 `Alternatives` 章节

5. 询问：`是否可以将这份 ADR 写入 docs/architecture/adr-[NNNN]-[slug].md？`

如果同意，则写入文件，并在需要时创建目录。

6. **更新架构注册表**

扫描已写入的 ADR，找出应注册的新架构立场：
- 它声明拥有的状态
- 它定义的接口契约（signal 签名、方法 API）
- 它声明的性能预算
- 它明确做出的 API 选择
- 它禁止的模式（Consequences → Negative 或明确的“不要使用 X”）

展示候选项：
```
Registry candidates from this ADR:
  NEW state ownership:      player_stamina → stamina-system
  NEW interface contract:   stamina_depleted signal
  NEW performance budget:    stamina-system: 0.5ms/frame
  NEW forbidden pattern:    polling stamina each frame (use signal instead)
  EXISTING (referenced_by update only): player_health → already registered ✅
```

询问：`是否可以使用这 [N] 个新立场更新 docs/registry/architecture.yaml？`

如果同意：追加新条目。绝不修改现有条目——如果某个立场正在变更，则将旧条目标记为 `status: superseded_by: ADR-[NNNN]` 并添加新条目。

**下一步：** 运行 `/architecture-review`，在 ADR 保存后验证覆盖范围。将任何 `Status: Blocked` 且依赖此 ADR 的 stories 更新为 `Status: Ready`。
