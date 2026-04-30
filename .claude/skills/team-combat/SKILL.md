---
name: team-combat
description: "编排战斗团队：协调 game-designer、gameplay-programmer、ai-programmer、technical-artist、sound-designer 和 qa-tester，端到端地设计、实现和验证战斗功能。"
argument-hint: "[战斗功能描述]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---
**参数检查：** 如果未提供战斗功能描述，输出：
> "用法：`/team-combat [战斗功能描述]` — 提供要设计和实现的战斗功能描述（例如：`近战格挡系统`、`远程武器散射`）。"
然后立即停止，不生成任何子代理或读取任何文件。

当使用有效参数调用此技能时，通过结构化流程编排战斗团队。

**决策点：** 在每个阶段转换时，使用 `AskUserQuestion` 将子代理的提案作为可选选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签捕获决策。用户必须批准后才能进入下一阶段。

## 团队组成
- **game-designer** — 设计机制，定义公式和边界情况
- **gameplay-programmer** — 实现核心游戏玩法代码
- **ai-programmer** — 为该功能实现 NPC/敌人 AI 行为
- **technical-artist** — 创建 VFX、着色器效果和视觉反馈
- **sound-designer** — 定义音频事件、撞击音效和环境战斗音频
- **engine specialist**（主要）— 验证架构和实现模式是否符合引擎惯用法（从 `.Codex/docs/technical-preferences.md` 的 Engine Specialists 部分读取）
- **qa-tester** — 编写测试用例并验证实现

## 如何委派

使用 Task 工具将每个团队成员生成为子代理：
- `subagent_type: game-designer` — 设计机制，定义公式和边界情况
- `subagent_type: gameplay-programmer` — 实现核心游戏玩法代码
- `subagent_type: ai-programmer` — 实现 NPC/敌人 AI 行为
- `subagent_type: technical-artist` — 创建 VFX、着色器效果、视觉反馈
- `subagent_type: sound-designer` — 定义音频事件、撞击音效、环境音频
- `subagent_type: [primary engine specialist]` — 针对架构和实现的引擎惯用法验证
- `subagent_type: qa-tester` — 编写测试用例并验证实现

始终在每个代理的提示中提供完整上下文（设计文档路径、相关代码文件、约束条件）。在流程允许的情况下并行启动独立代理（例如，阶段 3 的代理可以同时运行）。

## 流程

### 阶段 1：设计
委派给 **game-designer**：
- 在 `design/gdd/` 中创建或更新设计文档，涵盖：机制概述、玩家幻想、详细规则、带变量定义的公式、边界情况、依赖关系、带安全范围的调优旋钮，以及验收标准
- 输出：完成的设计文档

### 阶段 2：架构
委派给 **gameplay-programmer**（如果涉及 AI，则包括 **ai-programmer**）：
- 审查设计文档
- 设计代码架构：类结构、接口、数据流
- 识别与现有系统的集成点
- 输出：架构草图，包含文件列表和接口定义

然后生成 **primary engine specialist** 来验证提议的架构：
- 类/节点/组件结构是否符合固定引擎的惯用法？（例如，Godot 节点层次结构、Unity MonoBehaviour vs DOTS、Unreal Actor/Component 设计）
- 是否有应该使用的引擎原生系统，而不是自定义实现？
- 是否有在固定引擎版本中已弃用或更改的 API？
- 输出：引擎架构说明 — 在阶段 3 开始前整合到架构中

### 阶段 3：实现（尽可能并行）
并行委派：
- **gameplay-programmer**：实现核心战斗机制代码
- **ai-programmer**：实现 AI 行为（如果功能涉及 NPC 反应）
- **technical-artist**：创建 VFX 和着色器效果
- **sound-designer**：定义音频事件列表和混音说明

### 阶段 4：集成
- 将游戏玩法代码、AI、VFX 和音频连接在一起
- 确保所有调优旋钮都已公开且数据驱动
- 验证该功能与现有战斗系统配合工作

### 阶段 5：验证
委派给 **qa-tester**：
- 根据验收标准编写测试用例
- 测试设计中记录的所有边界情况
- 验证性能影响在预算范围内
- 为发现的任何问题提交错误报告

### 阶段 6：签署
- 收集所有团队成员的结果
- 报告功能状态：COMPLETE / NEEDS WORK / BLOCKED
- 列出任何未解决的问题及其分配的负责人

## 错误恢复协议

如果任何生成的代理（通过 Task）返回 BLOCKED、错误或无法完成：

1. **立即浮现**：在继续依赖阶段之前向用户报告"[AgentName]: BLOCKED — [原因]"
2. **评估依赖关系**：检查被阻塞代理的输出是否为后续阶段所需。如果是，则在没有用户输入的情况下不要越过该依赖点。
3. **通过 AskUserQuestion 提供选项**，包括以下选择：
   - 跳过此代理并在最终报告中注明缺口
   - 以更窄的范围重试
   - 在此停止并首先解决阻塞问题
4. **始终生成部分报告** — 输出已完成的任何内容。切勿因一个代理被阻塞而丢弃工作。

常见阻塞原因：
- 输入文件缺失（故事未找到、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；先运行 `/architecture-decision`
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 和故事之间的指令冲突 → 浮现冲突，不要猜测

## 文件写入协议

所有文件写入（设计文档、实现文件、测试用例）都委派给通过 Task 生成的子代理。每个子代理执行"我可以写入 [路径] 吗？"协议。此编排器不直接写入文件。

## 输出

一份摘要报告，涵盖：设计完成状态、每个团队成员的实现状态、测试结果以及任何未解决的问题。

判定：**COMPLETE** — 战斗功能已设计、实现和验证。
判定：**BLOCKED** — 一个或多个阶段无法完成；已生成部分报告，列出未解决的项目。

## 后续步骤

- 在关闭故事之前对实现的战斗代码运行 `/code-review`。
- 运行 `/balance-check` 以验证战斗公式和调优值。
- 如果需要 VFX、音频或性能优化，运行 `/team-polish`。
