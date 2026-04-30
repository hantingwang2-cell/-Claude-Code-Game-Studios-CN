# 示例会话：完整故事项生命周期 — /story-readiness → 实现 → /story-done

**上下文：** 独立开发者单人开发，处于制作中期冲刺。移动系统的游戏设计文档 (Game Design Document, GDD) 和架构都已完成。`/create-stories` 已为移动系统核心实现生成了一个故事项。

**初始状态：**
- `design/gdd/movement-system.md` — 已完成，包含全部 8 个章节
- `docs/architecture/movement-adr-001.md` — Status: Accepted
- `production/sprints/sprint-03.md` — 在 backlog 中列出了 STORY-MOV-001
- `production/stories/STORY-MOV-001.md` — 文件已存在，但尚未完成校验
- 还没有实现代码

**会话时长：** 约 50 分钟
**轮次数：** 13
**结果：** 故事项已校验为可开始开发，完成实现，并通过 `/story-done` 验证为完成

---

## 阶段 1：故事项就绪性检查

### 第 1 轮：用户运行就绪性检查

**用户：**
> /story-readiness production/stories/STORY-MOV-001.md

### 第 2 轮：代理校验故事项

**代理（通过 /story-readiness）：**
> 正在读取 `production/stories/STORY-MOV-001.md`...
>
> **STORY-MOV-001: Implement CharacterBody2D movement with terrain modifiers**
>
> 正在运行 4 项校验检查：
>
> **1. 设计完整性**
> - 引用的 GDD：`design/gdd/movement-system.md` ✅
> - GDD 章节覆盖：Detailed Rules ✅、Formulas ✅、Edge Cases ✅
> - 已嵌入 TR-ID：TR-MOV-001 到 TR-MOV-008 ✅
>
> **2. 架构完整性**
> - 引用的 ADR：`docs/architecture/movement-adr-001.md` ✅
> - ADR 状态：**Accepted** ✅ *（如果是 Proposed，将被 BLOCKED）*
> - 故事项中的 control manifest 版本：`2026-03-10` — 当前 manifest 也是 `2026-03-10` ✅
>
> **3. 范围清晰度**
> - 验收标准：9 项，全部可衡量 ✅
> - 已列出超出范围项：swimming、climbing ✅
> - 发现歧义：**1 处**
>   - ⚠️ 故事项写的是“roll direction follows last input direction”，但 GDD 写的是“roll in movement direction”——当玩家停下后立刻翻滚时，这两者会冲突。领取开发前需要澄清。
>
> **4. 完成定义**
> - 所需测试：formula functions 的单元测试 ✅
> - 集成信号：`on_stamina_event` 必须正确触发 ✅
>
> ---
> **结论：NEEDS WORK**
>
> 在开始实现之前，必须先解决这处歧义。你想现在就处理吗？这样我就可以把这个故事项标记为 ready。

### 第 3 轮：用户解决歧义

**用户：**
> Roll uses last movement direction. If player is standing still, roll uses facing direction instead.

### 第 4 轮：代理更新故事项

**代理：**
> 正在更新故事项的 Detailed Rules 部分：
>
> > Roll direction: last movement direction. If velocity is zero at roll input, roll uses current facing direction.
>
> 我可以把这段写入 `production/stories/STORY-MOV-001.md`，并将 Status 设为 `ready-for-dev` 吗？

**用户：**
> Yes

**代理写入更新。故事项状态：`ready-for-dev`。**

> **结论：READY**
> 这个故事项已经可以开始实现。你准备开始开发时就可以领取它。

---

## 阶段 2：实现

### 第 5 轮：用户开始实现

**用户：**
> Let's implement STORY-MOV-001. I'm ready to start coding.

### 第 6 轮：代理读取故事项与 ADR

**代理（gameplay-programmer）：**
> 正在读取 `production/stories/STORY-MOV-001.md`、`design/gdd/movement-system.md` 和 `docs/architecture/movement-adr-001.md`...
>
> **架构（来自 ADR-001）：**
> - `MovementComponent.gd` — 挂载到玩家场景上，不是 singleton
> - 地形修正值通过 `TerrainLayer.get_modifier(tile_position)` helper 查询
> - 体力事件通过 signal 发送（而不是直接调用 StaminaSystem）
>
> **我建议的文件结构：**
> ```
> src/gameplay/movement/
>   movement_component.gd       # CharacterBody2D logic, state machine
>   terrain_modifier_table.gd   # Const table: terrain_type -> {speed_mod, drain_mod}
> tests/unit/
>   test_movement_formulas.gd   # Unit tests for speed/drain calculations
> ```
>
> 我可以按这个结构继续吗？

**用户：**
> Yes

### 第 7 轮：代理实现并展示关键代码

**代理：**
> 正在实现 `movement_component.gd`。在我写入文件前，先给你看关键片段供确认：
>
> ```gdscript
> class_name MovementComponent
> extends Node
>
> signal stamina_event(type: String, amount: float)
>
> @export var base_walk_speed: float = 120.0
> @export var run_multiplier: float = 1.7
> @export var stamina_drain_walk: float = 2.0
> @export var stamina_drain_run: float = 6.0
> @export var stamina_cost_roll: float = 15.0
>
> var _is_carrying_heavy: bool = false
>
> func _physics_process(delta: float) -> void:
>     var terrain_mod := _get_terrain_modifier()
>     var effective_speed := _calculate_speed(terrain_mod)
>     # ...
> ```
>
> 所有数值都通过 `@export` 暴露，没有硬编码。你希望按这个方向实现吗？

**用户：**
> Looks good. Write it.

### 第 8–9 轮：代理写入文件和测试

**代理写入：**
- `src/gameplay/movement/movement_component.gd`
- `src/gameplay/movement/terrain_modifier_table.gd`
- `tests/unit/test_movement_formulas.gd`

**代理：**
> 文件已写入。正在运行可用的 lint 检查...
>
> 没有错误。测试文件已创建，包含 6 个单元测试，覆盖：
> - 步行速度公式（3 种地形类型）
> - 奔跑速度公式
> - 体力消耗计算
> - 翻滚体力消耗（包括速度为零与非零的边界情况）
>
> 仍需手动测试的内容：无敌帧、坡度阻挡、地形集成（需要运行场景）。

---

## 阶段 3：故事项完成

### 第 10 轮：用户手动测试并运行 /story-done

**用户：**
> I've tested it in the scene — everything works. /story-done production/stories/STORY-MOV-001.md

### 第 11 轮：代理执行完成审查

**代理（通过 /story-done）：**
> 正在读取故事项、GDD、ADRs...
>
> **Phase 1: Story Located** ✅ `production/stories/STORY-MOV-001.md`
>
> **Phase 2: Acceptance Criteria Verification**
>
> | # | Criterion | Verification | Status |
> |---|-----------|--------------|--------|
> | 1 | Walk speed correct on normal ground | Auto: formula unit tests pass | ✅ AUTO |
> | 2 | Run speed correct | Auto: formula unit tests pass | ✅ AUTO |
> | 3 | Run cancels at stamina 0 | Manual: user confirmed | ✅ MANUAL |
> | 4 | Roll invincibility frames work | Manual: user confirmed | ✅ MANUAL |
> | 5 | Terrain modifiers apply correctly | Manual: user confirmed | ✅ MANUAL |
> | 6 | Heavy carry disables run | Auto: not yet testable (inventory not integrated) | ⏳ DEFERRED |
> | 7 | Stamina signals fire correctly | Auto: integration test pending | ⏳ DEFERRED |
> | 8 | No hardcoded values | Auto: grep for magic numbers → 0 found | ✅ AUTO |
> | 9 | Slopes >45° block movement | Manual: user confirmed | ✅ MANUAL |
>
> **Phase 3: GDD/ADR Deviations**
>
> 正在根据 TR-ID 扫描实现...
>
> - TR-MOV-001 到 TR-MOV-007：✅ 已按规范实现
> - TR-MOV-008（heavy carry signal）：⚠️ ADVISORY — 延后到 inventory integration story。不是偏离，只是当前无法验证。
>
> **Phase 4: Manifest Staleness Check**
>
> 故事项 control manifest 版本 `2026-03-10` 与当前 manifest `2026-03-10` 一致。✅
>
> **Phase 5: Code Review Prompt**
>
> 建议在标记完成前运行 `/code-review src/gameplay/movement/`。这不是阻塞项。
>
> ---
> **完成报告：COMPLETE WITH NOTES**
>
> 故事项已完成。有两项标准延后到 inventory integration 再验证——应记录为 deferred，而不是 blocked。
>
> 我可以把故事项状态更新为 `Status: Complete`，添加 Completion Notes，并更新 `production/sprint-status.yaml` 吗？

**用户：**
> Yes

### 第 12 轮：代理关闭故事项

**代理写入：**
- 故事项 `Status: Complete` + Completion Notes（注明 deferred criteria）
- `production/sprint-status.yaml` — 将 STORY-MOV-001 设为 `done`

**代理：**
> STORY-MOV-001 已关闭。
>
> **已记录延后验证的标准**（会在 inventory integration story 中自动浮现）：
> - Heavy carry disables run（需要 inventory signal）
> - Stamina signal integration test（需要 stamina system）
>
> **当前冲刺中下一个 ready 的故事项：**
> - STORY-MOV-002: Stamina system — 这是逻辑上最合适的下一项（其下游依赖现已解除阻塞）
> - STORY-HUD-001: Movement HUD indicators — 现在也已解除阻塞
>
> 你接下来选择哪个，就对它运行 `/story-readiness`。

---

## 这个示例展示了什么

- **就绪性关卡能抓到真实问题**：如果没有 `/story-readiness`，翻滚方向的歧义会拖到实现阶段才临时决策
- **ADR 状态是强制门槛**：如果 `movement-adr-001.md` 是 `Proposed` 而不是 `Accepted`，故事项就会是 `BLOCKED`，实现也不会开始
- **Deferred criteria**：并不是每条验收标准都必须在故事项关闭时验证完；`/story-done` 会跟踪延后项，而不是阻止完成
- **TR-ID 引用**：故事项保存的是 `TR-MOV-001` 这类 ID，而不是直接引用 GDD 原文——这样后续即使清理了 GDD 的措辞，也不会误报偏离
- **sprint-status.yaml**：冲刺状态的单一事实来源，由 `/story-done` 更新，并由 `/sprint-status` 读取
- **Manifest version check**：确保故事项中的实现指导没有偏离当前架构决策
