---
name: team-level
description: "编排关卡设计团队：level-designer + narrative-director + world-builder + art-director + systems-designer + qa-tester，完成完整的区域/关卡创建。"
argument-hint: "[关卡名称或要设计的区域]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---

当此技能被调用时：

**决策点：** 在每个步骤转换时，使用 `AskUserQuestion` 将子代理的提案作为可选选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签捕获决策。用户必须批准后才能进入下一步。

1. **读取参数**，获取目标关卡或区域（例如 `tutorial`、`forest dungeon`、`hub town`、`final boss arena`）。

2. **收集上下文**：
   - 读取 `design/gdd/game-concept.md` 中的游戏概念
   - 读取 `design/gdd/game-pillars.md` 中的游戏支柱
   - 读取 `design/levels/` 中的现有关卡文档
   - 读取 `design/narrative/` 中的相关叙事文档
   - 读取该区域所属地区/派系的世界构建文档

## 如何委派

使用 Task 工具将每个团队成员作为子代理生成：
- `subagent_type: narrative-director` — 叙事目的、角色、情感弧线
- `subagent_type: world-builder` — 背景设定、环境叙事、世界规则
- `subagent_type: level-designer` — 空间布局、节奏、遭遇战、导航
- `subagent_type: systems-designer` — 敌人组合、战利品表、难度平衡
- `subagent_type: art-director` — 视觉主题、色彩方案、光照、资产需求
- `subagent_type: accessibility-specialist` — 导航清晰度、色盲安全、认知负荷
- `subagent_type: qa-tester` — 测试用例、边界测试、试玩检查清单

始终在每个代理的提示中提供完整上下文（游戏概念、支柱、现有关卡文档、叙事文档）。

3. **按顺序编排关卡设计团队**：

### 步骤 1：叙事 + 视觉方向（narrative-director + world-builder + art-director，并行）

同时生成所有三个代理 — 在等待任何结果之前发出所有三个 Task 调用。

生成 `narrative-director` 代理以：
- 定义此区域的叙事目的（这里发生什么故事节拍？）
- 识别关键角色、对话触发器和背景设定元素
- 指定情感弧线（玩家进入、期间、离开时应该有什么感受？）

生成 `world-builder` 代理以：
- 为该区域提供背景设定上下文（历史、派系存在、生态）
- 定义环境叙事机会
- 指定影响该区域游戏玩法的任何世界规则

生成 `art-director` 代理以：
- 为该区域建立视觉主题目标 — 这些是布局的**输入**，而非输出
- 定义该区域的色温和光照氛围（与相邻区域有何不同？）
- 指定形状语言方向（棱角分明的堡垒？有机洞穴？衰败的宏伟？）
- 命名将引导玩家的主要视觉地标
- 如果存在 `design/art/art-bible.md`，则读取它 — 将所有方向锚定在已建立的艺术圣经中

**art-director 在步骤 1 中的视觉目标必须作为明确约束传递给步骤 2 中的 level-designer**。布局决策在视觉方向内进行，而非在其之前。

**关卡：** 使用 `AskUserQuestion` 呈现所有三个步骤 1 的输出（叙事简报、背景设定基础、视觉方向目标）并在进入步骤 2 之前确认。

### 步骤 2：布局和遭遇战设计（level-designer）
将步骤 1 的完整输出作为上下文生成 `level-designer` 代理：
- 叙事简报（来自 narrative-director）
- 背景设定基础（来自 world-builder）
- **视觉方向目标（来自 art-director）** — 布局必须在这些目标内工作，而非与之矛盾

level-designer 应该：
- 设计空间布局（关键路径、可选路径、秘密）— 确保主要路线与步骤 1 中的视觉地标目标一致
- 定义节奏曲线（紧张高峰、休息区、探索区）— 与 narrative-director 的情感弧线协调
- 放置具有难度递进的遭遇战
- 设计环境谜题或导航挑战
- 定义兴趣点和地标以便寻路 — 这些必须与 art-director 指定的视觉地标匹配
- 指定入口/出口点以及与相邻区域的连接

**相邻区域依赖检查**：在生成布局后，检查 `design/levels/` 中 level-designer 引用的每个相邻区域。如果任何引用区域的 `.md` 文件不存在，则暴露差距：
> "关卡引用 [area-name] 作为相邻区域，但 `design/levels/[area-name].md` 不存在。"

使用 `AskUserQuestion` 提供选项：
- (a) 使用占位符引用继续 — 在关卡文档中将连接标记为 UNRESOLVED，并在摘要报告的开放跨关卡依赖部分列出
- (b) 暂停并首先运行 `/team-level [area-name]` 以建立该区域

不要为缺失的相邻区域编造内容。

**关卡：** 使用 `AskUserQuestion` 呈现步骤 2 的布局（包括任何未解决的相邻区域依赖）并在进入步骤 3 之前确认。

### 步骤 3：系统集成（systems-designer）
生成 `systems-designer` 代理以：
- 指定敌人组合和遭遇战公式
- 定义战利品表和奖励放置
- 相对于预期玩家等级/装备平衡难度
- 设计任何区域特定机制或环境危险
- 指定资源分配（生命值拾取、存档点、商店）

**关卡：** 使用 `AskUserQuestion` 呈现步骤 3 的输出并在进入步骤 4 之前确认。

### 步骤 4：制作概念 + 无障碍性（art-director + accessibility-specialist，并行）

**注意**：art-director 的方向性传递（视觉主题、色彩目标、氛围）发生在步骤 1。此传递是特定位置的制作概念 — 给定最终布局，每个特定空间看起来如何？

将步骤 2 的最终布局传递给 `art-director` 代理：
- 为关键空间（入口、关键遭遇战区域、地标、出口）制作特定位置的概念规格
- 指定哪些艺术资产是该区域独有的，哪些是从全局池共享的
- 为每个关键空间定义视线和光照设置（这些现在是基于布局的，而非方向性的）
- 指定该区域布局特定的 VFX 需求（天气体积、粒子、大气效果）
- 标记布局与步骤 1 目标产生视觉方向冲突的任何位置 — 将这些作为制作风险暴露

并行生成 `accessibility-specialist` 代理以：
- 审查关卡布局的导航清晰度（玩家能否在不仅依赖颜色的情况下定位自己？）
- 检查关键路径标识除颜色外还使用形状/图标/声音提示
- 审查任何谜题机制的认知负荷 — 标记任何需要同时保持超过 3 个状态的内容
- 检查关键游戏区域对色盲玩家有足够的对比度
- 输出：带严重性的无障碍性问题列表（BLOCKING / RECOMMENDED / NICE TO HAVE）

在继续之前等待两个代理返回。

**关卡：** 使用 `AskUserQuestion` 呈现步骤 4 的两个结果。如果 accessibility-specialist 返回任何 BLOCKING 问题，突出显示它们并提供：
- (a) 在步骤 5 之前返回 level-designer 和 art-director 重新设计标记的元素
- (b) 记录为已知的无障碍性差距，并在最终报告中明确记录该问题的情况下继续步骤 5

在用户确认任何 BLOCKING 无障碍性问题之前，不要进入步骤 5。

### 步骤 5：QA 规划（qa-tester）
生成 `qa-tester` 代理以：
- 为关键路径编写测试用例
- 识别边界和边缘情况（序列中断、软锁定）
- 为该区域创建试玩检查清单
- 定义关卡完成的验收标准

4. **编译关卡设计文档**，将所有团队输出组合到关卡设计模板格式中。

5. **保存到** `design/levels/[level-name].md`。

6. **输出摘要**，包括：区域概览、遭遇战数量、预估资产列表、叙事节拍、任何跨团队依赖或未解决的问题、开放的跨关卡依赖（引用但尚未设计的相邻区域，每个标记为 UNRESOLVED）以及无障碍性问题及其解决状态。

## 文件写入协议

所有文件写入（关卡设计文档、叙事文档、测试检查清单）都委派给通过 Task 生成的子代理。每个子代理执行"我可以写入 [path] 吗？"协议。此编排器不直接写入文件。

判定：**COMPLETE** — 关卡设计文档已生成，所有团队输出已编译。
判定：**BLOCKED** — 一个或多个代理被阻止；生成部分报告，列出未解决的项目。

## 后续步骤

- 运行 `/design-review design/levels/[level-name].md` 以验证完成的关卡设计文档。
- 一旦设计获得批准，运行 `/dev-story` 以实现关卡内容。
- 运行 `/qa-plan` 为此关卡生成 QA 测试计划。

## 错误恢复协议

如果任何生成的代理（通过 Task）返回 BLOCKED、错误或无法完成：

1. **立即暴露**：在继续依赖阶段之前向用户报告"[AgentName]: BLOCKED — [原因]"
2. **评估依赖**：检查被阻止的代理的输出是否被后续阶段所需。如果是，则在没有用户输入的情况下不要超过该依赖点。
3. **通过 AskUserQuestion 提供选项**，包括：
   - 跳过此代理并在最终报告中注明差距
   - 以更窄的范围重试
   - 在此停止并首先解决阻塞问题
4. **始终生成部分报告** — 输出已完成的任何内容。永远不要因为一个代理被阻止而丢弃工作。

常见阻塞问题：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；首先运行 `/architecture-decision`
- 范围太大 → 通过 `/create-stories` 拆分为两个故事
- ADR 和故事之间的指令冲突 → 暴露冲突，不要猜测
