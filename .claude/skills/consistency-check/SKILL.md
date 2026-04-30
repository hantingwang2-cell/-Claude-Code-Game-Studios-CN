---
name: consistency-check
description: "扫描所有 GDD 并与实体注册表进行对比，检测跨文档不一致性：同一实体具有不同属性、同一物品具有不同数值、同一公式具有不同变量。采用 Grep 优先方法——先读取注册表，然后仅针对冲突的 GDD 部分进行检查，而非完整文档读取。"
argument-hint: "[full | since-last-review | entity:<name> | item:<name>]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash
---

# Consistency Check 一致性检查

通过将所有 GDD 与实体注册表（`design/registry/entities.yaml`）进行对比来检测跨文档不一致性。采用 grep 优先方法：读取一次注册表，然后仅针对提及已注册名称的 GDD 部分进行检查——除非需要调查冲突，否则不进行完整文档读取。

**本技能是写入时的安全网。** 它能捕获 `/design-system` 的逐节检查可能遗漏的问题，以及 `/review-all-gdds` 的整体审查发现得太晚的问题。

**何时运行：**
- 编写每个新 GDD 后（在进入下一个系统之前）
- 在 `/review-all-gdds` 之前（以便该技能从干净的基线开始）
- 在 `/create-architecture` 之前（不一致性会污染下游的 ADR）
- 按需运行：`/consistency-check entity:[name]` 专门检查某个实体

**输出：** 冲突报告 + 可选的注册表修正

---

## Phase 1: 解析参数并加载注册表

**模式：**
- 无参数 / `full` — 检查所有已注册条目与所有 GDD
- `since-last-review` — 仅检查自上次审查报告以来修改的 GDD
- `entity:<name>` — 在所有 GDD 中检查一个特定实体
- `item:<name>` — 在所有 GDD 中检查一个特定物品

**加载注册表：**

```
Read path="design/registry/entities.yaml"
```

如果文件不存在或没有条目：
> "实体注册表为空。运行 `/design-system` 来编写 GDD——注册表会在每个 GDD 完成后自动填充。目前没有可检查的内容。"

停止并退出。

从注册表构建四个查找表：
- **entity_map**: `{ name → { source, attributes, referenced_by } }`
- **item_map**: `{ name → { source, value_gold, weight, ... } }`
- **formula_map**: `{ name → { source, variables, output_range } }`
- **constant_map**: `{ name → { source, value, unit } }`

统计已注册条目总数。报告：
```
注册表已加载：[N] 个实体，[N] 个物品，[N] 个公式，[N] 个常量
范围：[full | since-last-review | entity:name]
```

---

## Phase 2: 定位范围内的 GDD

```
Glob pattern="design/gdd/*.md"
```

排除：`game-concept.md`、`systems-index.md`、`game-pillars.md` — 这些不是系统 GDD。

对于 `since-last-review` 模式：
```bash
git log --name-only --pretty=format: -- design/gdd/ | grep "\.md$" | sort -u
```
限制为自最近的 `design/gdd/gdd-cross-review-*.md` 文件创建日期以来修改的 GDD。

在扫描前报告范围内的 GDD 列表。

---

## Phase 3: Grep 优先冲突扫描

对于每个已注册条目，在每个范围内的 GDD 中 grep 该条目的名称。
不要进行完整读取——仅提取匹配的行及其直接上下文（-C 3 行）。

这是核心优化：不是读取 10 个 GDD × 每个 400 行（4,000 行），而是 grep 50 个实体名称 × 10 个 GDD（50 次针对性搜索，每次命中返回约 10 行）。

### 3a: 实体扫描

对于 entity_map 中的每个实体：

```
Grep pattern="[entity_name]" glob="design/gdd/*.md" output_mode="content" -C 3
```

对于每个 GDD 命中，提取实体名称附近提及的值：
- 任何数值属性（计数、成本、持续时间、范围、比率）
- 任何分类属性（类型、等级、类别）
- 任何派生值（总计、输出、结果）
- entity_map 中注册的任何其他属性

将提取的值与注册表条目进行比较。

**冲突检测：**
- 注册表显示 `[entity_name].[attribute] = [value_A]`。GDD 显示 `[entity_name] has [value_B]`。→ **冲突**
- 注册表显示 `[item_name].[attribute] = [value_A]`。GDD 显示 `[item_name] is [value_B]`。→ **冲突**
- GDD 提及 `[entity_name]` 但未指定属性。→ **注意**（无冲突，仅无法验证）

### 3b: 物品扫描

对于 item_map 中的每个物品，在所有 GDD 中 grep 物品名称。提取：
- 售价 / 价值 / 金币价值
- 重量
- 堆叠规则（可堆叠 / 不可堆叠）
- 类别

与注册表条目值进行比较。

### 3c: 公式扫描

对于 formula_map 中的每个公式，在所有 GDD 中 grep 公式名称。提取：
- 公式附近提及的变量名称
- 提及的输出范围或上限值

与注册表条目进行比较：
- 不同的变量名称 → **冲突**
- 输出范围表述不同 → **冲突**

### 3d: 常量扫描

对于 constant_map 中的每个常量，在所有 GDD 中 grep 常量名称。提取：
- 常量名称附近提及的任何数值

与注册表值进行比较：
- 不同的数字 → **冲突**

---

## Phase 4: 深度调查（仅冲突）

对于 Phase 3 中发现的每个冲突，对冲突的 GDD 进行有针对性的完整章节读取以获取精确上下文：

```
Read path="design/gdd/[conflicting_gdd].md"
```
（如果文件较大，可使用更宽上下文的 Grep）

用完整上下文确认冲突。确定：
1. **哪个 GDD 是正确的？** 检查注册表中的 `source:` 字段——源 GDD 是权威所有者。任何与之矛盾的其他 GDD 都需要更新。
2. **注册表本身是否过时？** 如果源 GDD 在注册表条目写入后更新（检查 git log），注册表可能已过时。
3. **这是真正的设计变更吗？** 如果冲突代表有意的设计决策，解决方案是：更新源 GDD，更新注册表，然后修复所有其他 GDD。

对于每个冲突，分类为：
- **🔴 冲突** — 同名实体/物品/公式/常量在不同 GDD 中具有不同值。必须在架构开始前解决。
- **⚠️ 过时注册表** — 源 GDD 值已更改但注册表未更新。注册表需要更新；其他 GDD 可能已经正确。
- **ℹ️ 无法验证** — 提及了实体但未说明可比较的属性。不是冲突；仅记录引用。

---

## Phase 5: 输出报告

```
## Consistency Check Report 一致性检查报告
日期：[date]
已检查的注册表条目：[N 个实体，N 个物品，N 个公式，N 个常量]
已扫描的 GDD：[N] 个（[列出名称]）

---

### 发现的冲突（必须在架构前解决）

🔴 [实体/物品/公式/常量名称]
   注册表（来源：[gdd]）：[attribute] = [value]
   冲突于 [other_gdd].md：[attribute] = [different_value]
   → 需要解决：[要更改哪个文档以及更改为什么]

---

### 过时的注册表条目（注册表落后于 GDD）

⚠️ [条目名称]
   注册表显示：[value]（写入于 [date]）
   源 GDD 现在显示：[new value]
   → 更新注册表条目以匹配源 GDD，然后检查 referenced_by 文档。

---

### 无法验证的引用（无冲突，仅供参考）

ℹ️ [gdd].md 提及 [entity_name] 但未说明可比较的属性。
   未检测到冲突。无需操作。

---

### 干净的条目（未发现问题）

✅ [N] 个注册表条目在所有 GDD 中验证通过，无冲突。

---

结论：通过 | 发现冲突
```

**结论：**
- **通过** — 无冲突。注册表和 GDD 在所有检查值上一致。
- **发现冲突** — 检测到一个或多个冲突。列出解决步骤。

---

## Phase 6: 注册表修正

如果发现过时的注册表条目，询问：
> "我可以更新 `design/registry/entities.yaml` 来修复 [N] 个过时条目吗？"

对于每个过时条目：
- 更新 `value` / 属性字段
- 将 `revised:` 设置为今天的日期
- 添加带有旧值的 YAML 注释：`# was: [old_value] before [date]`

如果在 GDD 中发现不在注册表中的新条目，询问：
> "在 GDD 中发现 [N] 个实体/物品未在注册表中。我可以将它们添加到 `design/registry/entities.yaml` 吗？"

仅添加出现在多个 GDD 中的条目（真正的跨系统事实）。

**永远不要删除注册表条目。** 如果某个条目从所有 GDD 中移除，设置 `status: deprecated`。

写入后：结论：**完成** — 一致性检查已完成。
如果冲突仍未解决：结论：**阻塞** — [N] 个冲突需要在架构开始前手动解决。

### 6b: 追加到反思日志

如果发现任何 🔴 冲突条目（无论是否已解决），为每个冲突向 `docs/consistency-failures.md` 追加一个条目：

```markdown
### [YYYY-MM-DD] — /consistency-check — 🔴 冲突
**领域**：[涉及的系统领域]
**涉及的文档**：[源 GDD] vs [冲突的 GDD]
**发生了什么**：[具体冲突——实体名称、属性、不同的值]
**解决方案**：[如何修复，或"未解决——需要手动操作"]
**模式**：[通用教训，例如"在战斗 GDD 中定义的物品值在编写经济 GDD 前未被引用——始终先检查 entities.yaml"]
```

仅在 `docs/consistency-failures.md` 存在时追加。如果文件缺失，静默跳过此步骤——不要从此技能创建该文件。

---

## 后续步骤

- **如果通过**：运行 `/review-all-gdds` 进行整体设计理论审查，或如果所有 MVP GDD 已完成则运行 `/create-architecture`。
- **如果发现冲突**：修复标记的 GDD，然后重新运行 `/consistency-check` 以确认解决。
- **如果注册表过时**：更新注册表（Phase 6），然后重新运行以验证。
- 在编写每个新 GDD 后运行 `/consistency-check` 以尽早捕获问题，而不是在架构时才发现。
