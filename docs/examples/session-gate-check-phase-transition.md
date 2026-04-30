# 示例会话：/gate-check 阶段切换 —— Systems Design → Technical Setup

**上下文：** 独立开发者单人项目，第 5 周结束。Systems Design 阶段看起来已经完成——已撰写 6 份 MVP 游戏设计文档 (Game Design Document, GDD)，完成交叉评审，engine 也已配置完成。用户希望正式推进到 Technical Setup。

**初始状态：**
- `production/stage.txt` —— 当前为 `systems-design`
- `design/gdd/systems-index.md` —— 已列出 6 个 MVP 系统，且全部标记为 `Status: GDD Complete`
- `design/gdd/` —— 存在 6 个 GDD 文件
- `design/gdd/gdd-cross-review-2026-03-10.md` —— 交叉评审报告，结论：CONCERNS（1 条低优先级备注）
- Engine 已配置完成（Godot 4.6，`/setup-engine` 已完成）

**会话时长：** 约 20 分钟
**轮次：** 7
**结果：** 通过阶段门检查，`stage.txt` 更新为 `technical-setup`，并明确列出了下一步事项

---

## 第 1 轮：用户发起阶段门检查

**User:**
> /gate-check

## 第 2 轮：代理识别当前阶段并执行检查

**Agent (via /gate-check):**
> 正在读取 `production/stage.txt` —— 当前阶段：**systems-design**
>
> 正在执行阶段门：**Systems Design → Technical Setup**
>
> ---
> **必需产物检查清单：**
>
> | Artifact | Requirement | Status |
> |----------|-------------|--------|
> | `design/gdd/systems-index.md` | 文件存在，且列出所有 MVP 系统 | ✅ |
> | 各系统 GDD | 所有 MVP 系统都有对应 GDD | ✅ (6/6) |
> | 每份 GDD 的 `/design-review` | 每份 GDD 都已完成评审 | ✅（找到 6/6 条评审意见） |
> | 跨 GDD 评审报告 | 存在 `design/gdd/gdd-cross-review-*.md` | ✅ |
> | 交叉评审结论 | PASS 或 CONCERNS（不能是 FAIL） | ✅ CONCERNS |
> | Engine 已配置 | `production/stage.txt` 或 CLAUDE.md 中存在 engine 条目 | ✅ Godot 4.6 |
>
> ---
> **内容扫描：**
>
> 正在检查 GDD 完整性（每份都应包含 8 个必需章节）……
>
> | GDD | 缺失章节 |
> |-----|-----------------|
> | movement-system.md | 无 ✅ |
> | stamina-system.md | 无 ✅ |
> | combat-system.md | 无 ✅ |
> | inventory-system.md | 无 ✅ |
> | crafting-system.md | 无 ✅ |
> | exploration-system.md | 无 ✅ |
>
> ---
> **交叉评审中的关注点（来自 `gdd-cross-review-2026-03-10.md`）：**
>
> 1. ⚠️ LOW —— Crafting 和 inventory 都分别定义了 "item stack size"，且默认值不一致（crafting: 99，inventory: 64）。应由一个系统作为权威来源，另一个系统引用它。当前不构成阻塞——可在 ADR 中解决。
>
> ---
> **结论：PASS**
>
> 所有必需产物均已齐备。交叉评审中的问题属于 LOW 严重级别，可在 Technical Setup 阶段通过 ADR 解决。这在当前阶段属于正常发现。
>
> **我可以将 `production/stage.txt` 推进到 `technical-setup` 吗？**

## 第 3 轮：用户确认

**User:**
> Yes, advance it.

## 第 4 轮：代理更新阶段并说明下一步

**Agent:**
> 已更新 `production/stage.txt` → `technical-setup`
>
> ---
> **你现在处于：Technical Setup**
>
> 这个阶段会在进入正式生产编码前，先建立技术基础。你的目标是形成一套完整且已获批准的架构，让 Pre-Production 中写下的每个 story 在技术实现上都有清晰、无歧义的指导。
>
> **本阶段必做步骤（按顺序）：**
>
> 1. **`/create-architecture`** —— 编写主架构文档。内容包括系统拆分、数据流、层级边界和模块职责。
>
> 2. **`/architecture-decision`（每个重要技术选择一份）** —— 至少包括：
>    - Rendering 方案（2D camera、viewport 等）
>    - Save/load 策略
>    - Audio bus 架构
>    - 交叉评审中提出的 “item stack size authority” 问题（crafting vs inventory）
>
> 3. **`/architecture-review`** —— 校验所有 ADR 的完整性、依赖顺序以及与 GDD 的可追溯性。输出 TR-registry。
>
> 4. **`/create-control-manifest`** —— 将已 Accepted 的 ADR 转换成一份扁平化的程序员规则表。这是 implementation agents 在编码时会查阅的内容。
>
> 5. **`/gate-check`** —— Technical Setup → Pre-Production 阶段门检查。要求包括：架构文档、所有 ADR 均为 Accepted、control manifest 已完成，且依赖顺序问题已解决。
>
> **可选但推荐：**
> - 如果你有计划沿用的 prototype 代码，可执行一次 `/tech-debt` 扫描
> - 如果你还没有抓取 Godot 4.6 API 快照，可以重新运行 `/setup-engine`
>
> **提示：** 可以先从处理 item stack size 冲突的 `/architecture-decision` 开始。这是一个快速见效的小胜利，能在后续引发两个 ADR 歧义之前，先把这个开放问题关闭掉。

## 第 5 轮：用户询问交叉评审中的问题

**User:**
> What do I actually write in the ADR for the stack size conflict?

## 第 6 轮：代理给出建议

**Agent:**
> 这个 ADR 要决定的是：**由哪个系统拥有规范性的 `max_stack_size` 值？**
>
> 有两个可考虑的选项：
>
> **Option A: 由 inventory 持有**
> - `ItemData` resource（由 inventory 拥有）新增 `max_stack_size: int = 64`
> - Crafting 系统从 `ItemData` 读取该值，不再自行设置
> - 优点：inventory 成为所有 item 属性的单一事实来源
> - 缺点：crafting 侧需要知道去 inventory 数据中查找
>
> **Option B: 由 item data resource 持有（共享 resource）**
> - `ItemData.max_stack_size` 同时作为两个系统的权威来源
> - crafting 和 inventory 都从 `ItemData` 导入
> - 优点：单一来源，crafting 与 inventory 模块之间不会直接耦合
> - 缺点：共享数据层里要多维护一项内容
>
> 一旦有超过 2 个系统会用到 item data，多数工作室都会选择 B（共享 resource）。不过对于单人项目来说，这两个方案都成立。
>
> 运行 `/architecture-decision` 后，它会引导你完成 ADR 格式，其中包括 Dependencies 章节，用来把这份 ADR 关联回那两份 GDD。

## 第 7 轮：用户结束会话

**User:**
> Got it. I'll start with /architecture-decision for this.

**Agent:**
> 这是个很好的起点。ADR 会记录这个决策、背后的理由，以及它要满足的 GDD 需求——这样几个月后你再写代码时，依然能保留当初的决策依据。
>
> 你的阶段门推进已经记录完成。在 Technical Setup 期间，你随时都可以运行 `/help` 查看当前相对于必需清单的进度。

---

## 这个示例展示了什么

- **阶段门检查是自动执行的，不是人工填写表单**：代理会读取产物并执行检查——用户不需要自己填表
- **CONCERNS ≠ FAIL**：这条交叉评审问题属于 LOW 严重级别，因此可以通过阶段门。若是 FAIL，则必须先解决后才能推进
- **Stage.txt 是权威来源**：状态栏、`/help` 以及所有 skills 都会读取 `production/stage.txt` —— 在这里更新它后，后续每个 skill 看到的状态都会随之变化
- **下一步是阶段特定的**：代理不会泛泛地说一句“祝你好运”，而是给出专属于 Technical Setup 的有序检查清单
- **阶段门检查会暴露需要延续处理的工作**：stack size 冲突原本只是交叉评审里的备注；通过阶段门检查，它会变成一条明确的 ADR，而不是被遗漏
- **每个 gate 只推进一次**：用户明确确认后才会推进。阶段门不会自动前进；必须由人工确认。

---
