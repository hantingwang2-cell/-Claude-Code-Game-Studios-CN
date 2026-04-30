---
name: team-ui
description: "通过完整的 UX 流程编排 UI 团队：从 UX 规格编写到视觉设计、实现、审查和打磨。与 /ux-design、/ux-review 和工作室 UX 模板集成。"
argument-hint: "[UI 功能描述]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---
当此技能被调用时，通过结构化流程编排 UI 团队。

**决策点：** 在每个阶段转换时，使用 `AskUserQuestion` 向用户展示子代理的提案作为可选选项。在对话中写出代理的完整分析，然后用简洁的标签捕获决策。用户必须批准后才能进入下一阶段。

## 团队组成
- **ux-designer** — 用户流程、线框图、无障碍性、输入处理
- **ui-programmer** — UI 框架、屏幕、小部件、数据绑定、实现
- **art-director** — 视觉风格、布局打磨、与美术圣经的一致性
- **引擎 UI 专家** — 根据引擎特定的最佳实践验证 UI 实现模式（从 `.Codex/docs/technical-preferences.md` Engine Specialists → UI Specialist 读取）
- **accessibility-specialist** — 在第 4 阶段审计无障碍合规性

**此流程使用的模板：**
- `ux-spec.md` — 标准屏幕/流程 UX 规格
- `hud-design.md` — HUD 特定的 UX 规格
- `interaction-pattern-library.md` — 可重用的交互模式
- `accessibility-requirements.md` — 承诺的无障碍等级和要求

## 如何委派

使用 Task 工具将每个团队成员作为子代理生成：
- `subagent_type: ux-designer` — 用户流程、线框图、无障碍性、输入处理
- `subagent_type: ui-programmer` — UI 框架、屏幕、小部件、数据绑定
- `subagent_type: art-director` — 视觉风格、布局打磨、美术圣经一致性
- `subagent_type: [UI 引擎专家]` — 引擎特定的 UI 模式验证（例如 unity-ui-specialist、ue-umg-specialist、godot-specialist）
- `subagent_type: accessibility-specialist` — 无障碍合规性审计

始终在每个代理的提示中提供完整上下文（功能需求、现有 UI 模式、平台目标）。在流程允许的情况下并行启动独立代理（例如，第 4 阶段的审查代理可以同时运行）。

## 流程

### 第 1a 阶段：上下文收集

在设计任何内容之前，阅读并综合：
- `design/gdd/game-concept.md` — 平台目标和目标受众
- `design/player-journey.md` — 玩家到达此屏幕时的状态和上下文
- 与此功能相关的所有 GDD UI 需求部分
- `design/ux/interaction-patterns.md` — 要重用的现有模式（而非重新发明）
- `design/accessibility-requirements.md` — 承诺的无障碍等级（例如 Basic、Enhanced、Full）

**如果 `design/ux/interaction-patterns.md` 不存在**，立即指出差距：
> "interaction-patterns.md 不存在 — 没有可重用的现有模式。"

然后使用 `AskUserQuestion` 提供选项：
- (a) 首先运行 `/ux-design patterns` 以建立模式库，然后继续
- (b) 在没有模式库的情况下继续 — ui-programmer 将把所有创建的模式视为新模式，并在完成时将每个模式添加到新的 `design/ux/interaction-patterns.md`

不要仅从功能名称或 GDD 发明或假设模式。如果用户选择 (b)，在第 3 阶段明确指示 ui-programmer 将所有模式视为新模式，并在实现完成时将它们记录在 `design/ux/interaction-patterns.md` 中。在最终摘要报告中注明模式库状态（已创建 / 缺失 / 已更新）。

为 ux-designer 总结上下文简报：玩家在做什么、他们需要什么、适用哪些约束以及哪些现有模式相关。

### 第 1b 阶段：UX 规格编写

调用 `/ux-design [功能名称]` 技能或直接委派给 ux-designer，按照 `ux-spec.md` 模板生成 `design/ux/[feature-name].md`。

如果设计 HUD，使用 `hud-design.md` 模板而不是 `ux-spec.md`。

> **特殊情况说明：**
> - 对于 HUD 设计，使用 `argument: hud` 调用 `/ux-design`（例如 `/ux-design hud`）。
> - 对于交互模式库，在项目开始时运行一次 `/ux-design patterns`，并在后续阶段引入新模式时更新它。

输出：`design/ux/[feature-name].md`，填写所有必需的规格部分。

### 第 1c 阶段：UX 审查

规格完成后，调用 `/ux-review design/ux/[feature-name].md`。

**门控**：在判定为 APPROVED 之前不要进入第 2 阶段。如果判定为 NEEDS REVISION，ux-designer 必须解决标记的问题并重新运行审查。用户可以明确接受 NEEDS REVISION 风险并继续，但这必须是有意识的决定 — 在询问是否继续之前，通过 `AskUserQuestion` 展示具体问题。

### 第 2 阶段：视觉设计

委派给 **art-director**：
- 审查完整的 UX 规格（流程、线框图、交互模式、无障碍说明）— 不仅仅是线框图图像
- 从美术圣经应用视觉处理：颜色、排版、间距、动画风格
- 检查视觉设计是否保持无障碍合规性：验证颜色对比度，并确认颜色永远不是状态的唯一指示器（形状、文本或图标必须加强它）
- 指定美术流程所需的所有资产需求：指定尺寸的图标、背景纹理、字体、装饰元素 — 具有精确的尺寸和格式要求
- 确保与现有已实现的 UI 屏幕一致
- 输出：带有风格说明和资产清单的视觉设计规格

### 第 3 阶段：实现

在实现开始之前，生成**引擎 UI 专家**（从 `.Codex/docs/technical-preferences.md` Engine Specialists → UI Specialist）以审查 UX 规格和视觉设计规格，获取引擎特定的实现指导：
- 此屏幕应使用哪个引擎 UI 框架？（例如 Unity 中的 UI Toolkit vs UGUI，Godot 中的 Control 节点 vs CanvasLayer，Unreal 中的 UMG vs CommonUI）
- 对于提议的布局或交互模式，有哪些引擎特定的注意事项？
- 引擎推荐的小部件/节点结构？
- 输出：引擎 UI 实现说明，在 ui-programmer 开始之前交给他们

如果未配置引擎，跳过此步骤。

委派给 **ui-programmer**：
- 按照 UX 规格和视觉设计规格实现 UI
- **使用 `design/ux/interaction-patterns.md` 中的模式** — 不要重新发明已经指定的模式。如果某个模式几乎适合但需要修改，记录偏差并标记以供 ux-designer 审查。
- **UI 永远不拥有或修改游戏状态** — 仅显示；为所有玩家操作发出事件
- 所有文本通过本地化系统 — 没有硬编码的面向玩家的字符串
- 支持两种输入方法（键盘/鼠标和手柄）
- 根据 `design/accessibility-requirements.md` 中承诺的等级实现无障碍功能
- 将数据绑定连接到游戏状态
- **如果在实现过程中创建了任何新的交互模式**（即模式库中尚不存在的内容），在标记实现完成之前将其添加到 `design/ux/interaction-patterns.md`
- 输出：已实现的 UI 功能

### 第 4 阶段：审查（并行）

并行委派：
- **ux-designer**：验证实现是否与线框图和交互规格匹配。测试纯键盘和纯手柄导航。检查无障碍功能是否正常运行。
- **art-director**：验证与美术圣经的视觉一致性。在最小和最大支持的分辨率下检查。
- **accessibility-specialist**：根据 `design/accessibility-requirements.md` 中记录的承诺无障碍等级验证合规性。将任何违规标记为阻塞项。

所有三个审查流程必须在进入第 5 阶段之前报告。

### 第 5 阶段：打磨

- 解决所有审查反馈
- 验证动画可跳过并尊重玩家的动作减少偏好
- 确认 UI 声音通过音频事件系统触发（无直接音频调用）
- 在所有支持的分辨率和宽高比下测试
- **验证 `design/ux/interaction-patterns.md` 是最新的** — 如果在此功能实现期间引入了任何新模式，确认它们已添加到库中
- **确认所有 HUD 元素遵守** `design/ux/hud.md` 中定义的**视觉预算**（元素数量、屏幕区域分配、最大不透明度值）

## 快速参考 — 何时使用哪个技能

- `/ux-design` — 从头开始为屏幕、流程或 HUD 编写新的 UX 规格
- `/ux-review` — 在实现之前验证完成的 UX 规格
- `/team-ui [功能]` — 从概念到打磨的完整流程（内部调用 `/ux-design` 和 `/ux-review`）
- `/quick-design` — 不需要完整新 UX 规格的小型 UI 更改

## 错误恢复协议

如果任何生成的代理（通过 Task）返回 BLOCKED、错误或无法完成：

1. **立即指出**：在继续依赖阶段之前向用户报告"[AgentName]: BLOCKED — [原因]"
2. **评估依赖关系**：检查被阻塞代理的输出是否被后续阶段所需。如果是，在没有用户输入的情况下不要越过该依赖点。
3. **通过 AskUserQuestion 提供选项**：
   - 跳过此代理并在最终报告中注明差距
   - 以更窄的范围重试
   - 在此停止并首先解决阻塞项
4. **始终生成部分报告** — 输出已完成的任何内容。永远不要因为一个代理被阻塞而丢弃工作。

常见阻塞项：
- 输入文件缺失（故事未找到、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；首先运行 `/architecture-decision`
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 和故事之间的指令冲突 → 指出冲突，不要猜测

## 文件写入协议

所有文件写入（UX 规格、交互模式库更新、实现文件）都委派给子代理和子技能（`/ux-design`、`ui-programmer`）。每个都执行"我可以写入 [路径] 吗？"协议。此编排器不直接写入文件。

## 输出

涵盖以下内容的摘要报告：UX 规格状态、UX 审查判定、视觉设计状态、实现状态、无障碍合规性、输入方法支持、交互模式库更新状态以及任何未解决的问题。

判定：**COMPLETE** — UI 功能通过完整流程交付（UX 规格 → 视觉 → 实现 → 审查 → 打磨）。
判定：**BLOCKED** — 流程停止；在停止之前指出阻塞项及其阶段。

## 后续步骤

- 如果尚未批准，对最终规格运行 `/ux-review`。
- 在关闭故事之前对 UI 实现运行 `/code-review`。
- 如果需要视觉或音频打磨，运行 `/team-polish`。
