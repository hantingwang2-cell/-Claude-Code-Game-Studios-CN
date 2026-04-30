# 示例会话：/adopt —— 存量项目上手 (Brownfield Project Onboarding)

**背景：** 开发者在发现这套代理系统之前，已经开发这款游戏 3 个月了。现在他们已经有代码、一些设计文档和零散笔记——但这些内容都不是技能可直接使用的正确格式。

**初始状态：**
- `src/gameplay/` —— 约 4000 行 Godot 4.6 GDScript
- `design/` —— 3 个 markdown 文件，包含粗略设计笔记（不是 GDD 模板格式）
- 没有 `design/gdd/` 目录
- 没有 `docs/architecture/` 目录
- 没有 `production/` 目录
- 没有 `design/gdd/systems-index.md`
- 已存在 CLAUDE.md（已配置引擎：Godot 4.6）

**会话时长：** 约 30 分钟
**轮次：** 8
**结果：** 已写出 adoption plan，并立即补齐了最紧急的缺口（缺失的 system index）

---

## 第 1 轮：用户调用 /adopt

**用户：**
> /adopt

## 第 2 轮：代理检测项目状态

**代理（technical-director，通过 /adopt，context: fork）：**
> 正在运行 brownfield audit...
>
> **第 1 阶段：项目状态检测**
>
> | 制品类别 | 发现情况 | 说明 |
> |------------------|-------|-------|
> | 引擎配置 | ✅ | CLAUDE.md 中为 Godot 4.6 |
> | 源代码 | ✅ | `src/gameplay/` 中约 4000 行 |
> | 设计文档 | ⚠️ | `design/` 中有 3 个文件，但不是 GDD 格式 |
> | 架构文档 | ❌ | 缺少 `docs/architecture/` |
> | 系统索引 | ❌ | 缺少 `design/gdd/systems-index.md` |
> | 生产追踪 | ❌ | 缺少 `production/` 目录 |
> | Sprint / Story 文件 | ❌ | 无 |
>
> **第 2 阶段：格式审计（现有文件）**
>
> 正在检查 3 个设计文件的内部结构...
>
> *`design/combat-notes.md`:*
> - 有非正式笔记，没有使用 GDD 模板章节
> - 包含内容：一些规则说明、一个伤害公式、粗略平衡数值
> - 相比 GDD 模板缺失：Overview、Player Fantasy、Edge Cases、Dependencies、Tuning Knobs、Acceptance Criteria（8 个章节中缺 6 个）
>
> *`design/crafting-ideas.md`:*
> - 头脑风暴式笔记，没有结构
> - 没有公式，也没有验收标准
> - 属于早期概念思考——可作为 GDD 输入，但本身还不是 GDD
>
> *`design/inventory.md`:*
> - 最接近 GDD —— 已有 Overview 和 Rules 两个章节
> - 缺失：Player Fantasy、Formulas、Edge Cases、Tuning Knobs、Acceptance Criteria（8 个章节中缺 5 个）
>
> **第 3 阶段：缺口分类**
>
> | 缺口 | 严重级别 | 原因 |
> |-----|----------|--------|
> | 没有 systems index | BLOCKING | `/design-system`、`/create-stories`、`/gate-check` 都依赖它 |
> | GDD 文件不符合模板格式 | HIGH | 技能无法从格式错误的 GDD 中引用 TR-ID |
> | 没有架构文档 | HIGH | 无法运行 `/architecture-review` 或 `/create-control-manifest` |
> | 没有生产追踪 | MEDIUM | Sprint 和 Story 相关技能无法工作，但在生产阶段前还不是必须 |
> | `design/crafting-ideas.md` —— 仅有 pre-GDD 内容 | LOW | 作为输入仍然有用；只有在真正阻塞前才需要完整编写 GDD |

## 第 3 轮：代理给出迁移方案

**代理：**
> **第 4 阶段：迁移方案**
>
> 按顺序执行的 7 个步骤，可让你的项目完全对齐当前体系。**绝不会覆盖你现有内容**——每一步都只补缺，不重写。
>
> | # | 步骤 | 技能 | 优先级 | 说明 |
> |---|------|-------|----------|-------|
> | 1 | 创建 `design/gdd/systems-index.md` | `/map-systems` 或 `/adopt` inline | BLOCKING | 解锁所有下游技能 |
> | 2 | 将 `design/inventory.md` 补齐式改造成 GDD 格式 | `/design-system retrofit design/inventory.md` | HIGH | 补上缺失的 5 个章节，保留你已有内容 |
> | 3 | 将 `design/combat-notes.md` 补齐式改造成 GDD 格式 | `/design-system retrofit design/combat-notes.md` | HIGH | 补上缺失的 6 个章节 |
> | 4 | 将 `design/crafting-ideas.md` 转成完整 GDD | `/design-system crafting`（新编写，以 ideas 作为输入） | MEDIUM | 这不是 retrofit——原文档太松散，不适合补齐 |
> | 5 | 从现有代码中反向生成架构 ADR | `/reverse-document` + `/architecture-decision` | HIGH | 提炼代码中已经做出的决策 |
> | 6 | 创建主架构文档 | `/create-architecture` | HIGH | 在 ADR 之后进行 |
> | 7 | 建立生产追踪体系 | `/sprint-plan new` | MEDIUM | 放在架构阶段之后 |
>
> **重要：** 第 1 步必须先完成，其他步骤则可以并行进行，或根据你的优先级调整顺序。
>
> 我可以把这份方案写入 `docs/adoption-plan-2026-03-12.md` 吗？

**用户：**
> Yes. Write it.

**代理写入 adoption plan。**

## 第 4 轮：代理提出先修复最紧急的缺口

**代理：**
> 当前 **BLOCKING** 缺口是缺少 `design/gdd/systems-index.md`。
>
> 我现在就可以读取你现有的代码和设计文档，推断出你已经做了哪些系统，并直接创建它。相比从零运行 `/map-systems`，这样更快——我会先基于现状填好，再由你确认或调整。
>
> 你希望我现在就做吗？

**用户：**
> Yes, do it.

## 第 5 轮：代理读取代码库并起草 systems index

**代理：**
> 正在读取 `src/gameplay/` 以推断系统...
>
> 在代码中发现这些系统边界：
>
> - `src/gameplay/combat/` —— 伤害计算、命中检测、状态效果
> - `src/gameplay/inventory/` —— 物品管理、重量、堆叠
> - `src/gameplay/crafting/` —— 配方查找、结果生成（依赖 inventory）
> - `src/gameplay/movement/` —— CharacterBody2D、地形修正（combat 会引用它做站位）
> - `src/gameplay/ui/` —— HUD、背包界面、对话框
> - `src/gameplay/world/` —— tile map、地形类型、chunk loading
>
> **systems index 草稿：**
>
> | System | Category | Priority | Dependencies | GDD Status |
> |--------|----------|----------|--------------|------------|
> | Movement | Foundation | MVP | None | ❌ Missing |
> | World/Terrain | Foundation | MVP | Movement | ❌ Missing |
> | Combat | Core | MVP | Movement | ⚠️ Needs retrofit |
> | Inventory | Core | MVP | None | ⚠️ Needs retrofit |
> | Crafting | Feature | MVP | Inventory | ❌ Pre-GDD only |
> | UI / HUD | Presentation | MVP | Combat, Inventory, Movement | ❌ Missing |
>
> 看起来对吗？有没有遗漏，或者分类不对的地方？

**用户：**
> Looks right. Add a Stamina system — it's in combat/ but should be its own system.

**代理：**
> 已添加 Stamina，归类为 Core / MVP 系统：
>
> | Stamina | Core | MVP | Movement, Combat | ❌ Missing |
>
> 同时更新依赖关系：Movement 依赖于 Stamina（移动会消耗它）。
>
> 我可以把它写入 `design/gdd/systems-index.md` 吗？

## 第 6 轮：用户批准

**用户：**
> Yes

**代理写入 `design/gdd/systems-index.md`。**

## 第 7 轮：代理说明现在解锁了什么

**代理：**
> `design/gdd/systems-index.md` 已创建。
>
> **BLOCKING 缺口已解决。** 现在以下技能都可以运行了：
>
> - ✅ `/design-system [name]` —— 为任意系统引导式编写 GDD
> - ✅ `/design-system retrofit [path]` —— 为现有文档补齐缺失章节
> - ✅ `/gate-check` —— 现在已有 systems index 可供校验
> - ✅ `/help` —— 现在可以显示正确的阶段工作流
>
> **推荐的下一步（来自 adoption plan）：**
>
> 1. 运行 `/design-system retrofit design/inventory.md` —— 这是你现有文档里最完整的一份，最容易先拿下
> 2. 运行 `/design-system retrofit design/combat-notes.md`
> 3. 运行 `/design-system crafting` —— 以你的 ideas 文件为输入，编写 crafting GDD
>
> 完成这 3 步后，你将有 7 个系统中的 5 个拥有完整 GDD。然后再运行 `/review-all-gdds`，在进入架构阶段前先发现跨系统一致性问题。

## 第 8 轮：用户确认方案

**用户：**
> Perfect. I'll start with the inventory retrofit.

**代理：**
> 运行：
> ```
> /design-system retrofit design/inventory.md
> ```
>
> 这个技能会识别你现有的 Overview 和 Rules 章节，告诉你 8 个章节里哪些还缺失，并且只对这些缺口运行章节补齐流程。你现有的内容不会被改动。

---

## 本示例展示了什么

- **审计的是格式，不只是存在性**：`/adopt` 不只是检查文件是否存在——还会检查其内部结构是否符合技能预期。哪怕文件名叫 `gdd.md`，只要没有模板章节，依然会被标记为缺口。
- **是迁移，不是替换**：现有内容永远不会被覆盖。方案只负责补缺。
- **优先暴露 BLOCKING 缺口**：缺失 systems index 会被标记为 BLOCKING，因为它阻碍了最多技能的运行。
- **当场补齐最紧急缺口**：代理不只是报告问题，而是会在同一会话中直接提出立即修复。
- **从代码中推断**：systems index 是根据代码库结构引导生成的，而不是从零手写——存量代码本身已经包含答案。
- **区分 retrofit 与新编写**：`/design-system retrofit` 处理“已有但不完整”的文档；完整的 `/design-system` 用于全新文档。adoption plan 会明确区分每个文件适用哪一种。
- **Context: fork**：`/adopt` 在 forked context 中运行，避免全仓库大规模读文件污染主会话上下文。
适用哪一种方式。
- **Context: fork**：`/adopt` 会在 forked context 中运行，避免对整个代码库的大量读取污染主会话上下文。
