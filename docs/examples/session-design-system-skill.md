# 示例会话：使用 /design-system 编写 GDD

**上下文：** 独立游戏开发者单人开发，项目第 3 周。`/map-systems` 已运行，并生成了 `design/gdd/systems-index.md`。移动系统被列为 MVP 层级、Foundation 优先级。

**初始状态：**
- `design/gdd/game-concept.md` 已存在（生存制作游戏，2D，Godot 4.6）
- `design/gdd/systems-index.md` 已存在（已识别 15 个系统，移动系统在设计顺序中排第一）
- 尚未编写任何单系统 GDD
- 移动系统没有上游依赖（它是基础）

**会话时长：** 约 60 分钟
**轮次：** 14
**结果：** 完成 `design/gdd/movement-system.md`，全部 8 个必填章节均已写入文件，可直接进入 `/design-review`

---

## Turn 1：用户调用技能

**用户：**
> /design-system movement

## Turn 2：代理加载上下文并展示计划

**代理（game-designer，通过 /design-system）：**
> 我先加载上下文再开始：
>
> - 读取 `design/gdd/game-concept.md` —— 生存制作、重探索、孤身幸存者被困在外星星球
> - 读取 `design/gdd/systems-index.md` —— 移动系统属于 **Foundation / MVP**，无上游依赖，下游包括：战斗、探索、体力
> - 未找到已有的移动系统 GDD —— 从头开始
>
> **技术可行性预检查：**
>
> | 领域 | 信号 |
> |--------|--------|
> | 引擎 | Godot 4.6 —— `CharacterBody2D` 配合 `move_and_slide()` 支持成熟 |
> | 物理 | Jolt 现已是 4.6 默认方案 —— 2D 移动不受影响，但后续做 3D 时需要注意 |
> | 下游风险 | 体力系统被列为下游依赖 —— 移动系统必须暴露一个体力回调 hook |
>
> GDD 模板有 **8 个必填章节**。我们按顺序逐个完成：
> `Overview → Player Fantasy → Detailed Rules → Formulas → Edge Cases → Dependencies → Tuning Knobs → Acceptance Criteria`
>
> 我会先给你看每一节的草稿，你批准或修改后，我再写入文件，然后继续下一节。
>
> 现在先创建文件骨架，填入空的章节标题 —— 我可以写入 `design/gdd/movement-system.md` 并加入占位内容吗？

**用户：**
> 可以

**代理写入** `design/gdd/movement-system.md`，包含 8 个空章节标题。

---

## Turn 3：第 1 节 —— Overview

**代理：**
> **第 1 节草稿 —— Overview：**
>
> > 移动系统是玩家与世界交互的主要接口。它决定这名孤身幸存者如何行走、奔跑、翻滚，以及穿越外星地形。移动具有明确的物理基础——这颗星球的重力高于地球，而幸存者本身也处于体力透支状态——但同时仍足够灵敏，不会妨碍玩家操作。该系统将直接影响探索节奏、战斗站位以及体力系统。
>
> 这是否符合你的想法？

**用户：**
> 不错，但加一点关于地形的内容——不同表面会减速，或者有摩擦力修正。

**代理：**
> 已修改：
>
> > 移动系统是玩家与世界交互的主要接口。它决定这名孤身幸存者如何行走、奔跑、翻滚，以及穿越外星地形。移动具有明确的物理基础——这颗星球的重力高于地球，而幸存者本身也处于体力透支状态——但同时仍足够灵敏，不会妨碍玩家操作。地形表面会施加摩擦力与速度修正（如湿滑岩石、沙地、浅水），让导航本身成为一项有意义的技巧。该系统将直接影响探索节奏、战斗站位以及体力系统。
>
> 我可以把这段写入文件中的第 1 节吗？

**用户：**
> 可以

**代理将第 1 节写入文件。**

---

## Turn 4：第 2 节 —— Player Fantasy

**代理：**
> **第 2 节草稿 —— Player Fantasy：**
>
> > 玩家应当感觉自己是一名疲惫但有能力的幸存者——不是超级英雄，也不是毫无还手之力。游戏前期的移动应当是克制、费力的；而随着时间推进，玩家会逐步掌握流畅感。在穿越外星地形时，目标体验是谨慎导航，并在某些时刻进入紧迫状态（例如逃离威胁、跃过裂缝）。其核心幻想 (player fantasy) 是“我了解这片地形”——随着玩家逐渐内化摩擦系统，每种表面类型都会变得可读、可控。
>
> 通过、修改，还是换个方向？

**用户：**
> 很喜欢。写进去。

**代理将第 2 节写入文件。**

---

## Turn 5：第 3 节 —— Detailed Rules

**代理：**
> **第 3 节草稿 —— Detailed Rules：**
>
> > **基础状态：**
> > - **Walk**（默认）：完整方向控制，中等速度，低体力消耗
> > - **Run**（按住 Shift）：更快，每秒中等体力消耗 —— 当体力降到 0 时自动取消
> > - **Roll/Dodge**（轻按 Space）：朝移动方向快速突进，短暂无敌帧，高体力消耗（固定值）
> > - **Idle**：无移动输入，体力以满速恢复
> >
> > **地形修正：**
> > - 普通地面：1.0x 速度倍率，标准摩擦
> > - 沙地/松软土壤：0.8x 速度，1.1x 体力消耗（更难移动）
> > - 湿滑岩石：1.1x 速度，停止时摩擦减小（玩家会滑过头）
> > - 浅水（没过脚踝）：0.7x 速度，无摩擦修正
> > - 深水：禁用当前移动，改为游泳（独立系统，不在本范围内）
> >
> > **碰撞：**
> > - `CharacterBody2D + move_and_slide()`；启用贴墙滑动
> > - 45° 及以下坡面可正常行走；大于 45° 则被阻挡
> > - 支持单向平台（按 Down + Jump 下落穿透）
>
> 这部分内容比较多 —— 你想让我删减还是补充哪里？

**用户：**
> 加上这一条：搬运重物时不能跑步（比如搬大块资源）。

**代理：**
> 已补充到 Run 规则：
> > - **Run**（按住 Shift）：更快，每秒中等体力消耗 —— 当体力降到 0 时自动取消。**搬运重物时禁用**（由 inventory system 广播信号）。
>
> 写入文件吗？

**用户：**
> 可以

**代理将第 3 节写入文件。**

---

## Turn 6：第 4 节 —— Formulas

**代理：**
> **第 4 节草稿 —— Formulas：**
>
> 我先定义变量，再给出公式：
>
> | Variable | Type | Description |
> |----------|------|-------------|
> | `base_walk_speed` | float | 基础步行速度，单位 px/s（可调） |
> | `run_multiplier` | float | 奔跑速度 = 步行速度 × 该值 |
> | `terrain_speed_mod` | float | 按地形区分的速度倍率（0.7–1.1） |
> | `stamina_drain_walk` | float | 步行时每秒消耗的体力值 |
> | `stamina_drain_run` | float | 奔跑时每秒消耗的体力值 |
> | `stamina_cost_roll` | float | 每次翻滚固定消耗的体力值 |
> | `terrain_drain_mod` | float | 按地形区分的体力消耗倍率 |
>
> **有效速度：**
> ```
> effective_speed = base_walk_speed × run_multiplier (if running, else 1.0) × terrain_speed_mod
> ```
>
> **体力消耗（每秒）：**
> ```
> drain_per_sec = stamina_drain_walk (or stamina_drain_run if running) × terrain_drain_mod
> ```
>
> **翻滚体力消耗（固定值）：**
> ```
> stamina_after_roll = current_stamina - stamina_cost_roll
> (clamped to 0 — roll still executes, but player lands with 0 stamina)
> ```
>
> 这些变量名和公式通过吗？还是要调整？

**用户：**
> 看起来对。写进去。

**代理将第 4 节写入文件。**

---

## Turn 7–9：第 5、6、7 节

*（这些部分遵循相同模式 —— 代理起草，用户批准或提出小幅修改，代理在进入下一节前将每一节写入文件。此处简写。）*

**第 5 节 —— Edge Cases** 包含：
- 玩家翻滚撞墙（动画播完，但不获得位移加成）
- 奔跑中体力降到 0（平滑切换为步行，不出现顿挫）
- 两种地形类型重叠时（取较低倍率）
- 在湿滑岩石上翻滚（停止时仍受湿滑摩擦影响，但翻滚本身不受影响）

**第 6 节 —— Dependencies** 包含：
- **Stamina system**（下游）：移动系统暴露 `on_stamina_event(type: String, amount: float)` 信号
- **Inventory system**（下游）：监听 `carrying_heavy_object_changed(is_heavy: bool)` 信号
- **Input system**：移动方向来自 `InputMap` —— 使用标准 Godot action 名称（`ui_left`、`ui_right` 等）
- **Terrain layer**：地形修正查询由 tile metadata 驱动

**第 7 节 —— Tuning Knobs** 包含：
- `base_walk_speed`（默认：120 px/s）
- `run_multiplier`（默认：1.7）
- 按地形区分的速度与消耗修正（4 种地形类型表）
- `stamina_drain_walk`、`stamina_drain_run`、`stamina_cost_roll`

---

## Turn 10：第 8 节 —— Acceptance Criteria

**代理：**
> **第 8 节草稿 —— Acceptance Criteria：**
>
> 这些是可验证的完成条件，用来证明该系统已经完成：
>
> - [ ] 玩家在普通地面上以 `base_walk_speed` 行走（通过 debug overlay 测量）
> - [ ] 玩家在普通地面上以 `base_walk_speed × run_multiplier` 奔跑
> - [ ] 当体力降到 0 时，奔跑会自动取消，无需额外输入
> - [ ] 翻滚具有正确的无敌帧（通过 hitbox debug mode 验证）
> - [ ] 每种地形类型都会施加正确的速度修正（QA table 记录在 sprint plan 中）
> - [ ] 搬运重物时会禁用奔跑（通过 inventory integration 测试）
> - [ ] 体力系统在步行、奔跑、翻滚期间都会收到 `on_stamina_event` 信号
> - [ ] 所有移动数值都来自 exported variables —— 代码中不得硬编码数字
>
> 这些是否涵盖了你对“完成”的定义？

**用户：**
> 加一条关于坡面的——确保大于 45 度的坡会阻挡移动。

**代理：**
> 已添加：
> - [ ] 坡度 ≤45° 时可正常通过；坡度 >45° 时阻挡移动（玩家会滑回去）
>
> 写入文件吗？

**用户：**
> 可以，写进去。

**代理将第 8 节写入文件。**

---

## Turn 11：完成总结

**代理：**
> 全部 8 个章节已写入 `design/gdd/movement-system.md`。
>
> **GDD 状态：**
> - ✅ Overview
> - ✅ Player Fantasy
> - ✅ Detailed Rules
> - ✅ Formulas
> - ✅ Edge Cases
> - ✅ Dependencies（暴露 2 个信号：stamina_event、carrying_heavy）
> - ✅ Tuning Knobs
> - ✅ Acceptance Criteria
>
> **已做出的关键决策：**
> - 地形修正通过 tile metadata 实现（而不是代码常量）
> - 翻滚采用固定体力消耗（不是按秒消耗）
> - 搬运重物禁用奔跑（由信号驱动，而不是硬编码判断）
>
> **建议的下一步：** 在继续队列中的下一个系统之前，先运行 `/design-review design/gdd/movement-system.md`（根据 systems-index 的依赖顺序，下一个是体力系统）。
>
> 这次评审会检查完整性、内部一致性，并在你基于这份 GDD 继续构建之前，找出需要修订的地方。

---

## 这个示例展示了什么

- **增量写入文件**：每个章节都在获批后立即写盘 —— 即使会话崩溃，最多只会丢失一个正在编写中的章节
- **模板填充**：GDD 模板中的 8 个章节是通过对话逐步落成具体内容，而不是一次性批量生成
- **依赖信号设计**：代理会在 Dependencies 章节主动指出下游系统所需的信号契约（体力、背包）
- **技术可行性预检查**：代理在设计开始前就指出 Jolt 物理变更，而不是等到实现出问题后才发现
- **逐节循环**：不会一次性抛出完整草稿 —— 每一节都是一个小而可审阅的单元
- **恢复机制**：如果会话崩溃，代理会在重启后重新读取文件，并从第一个空章节继续进行
