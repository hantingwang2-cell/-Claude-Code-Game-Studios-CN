---
name: team-audio
description: "编排音频团队：audio-director + sound-designer + technical-artist + gameplay-programmer，完成从指导到实现的完整音频流程。"
argument-hint: "[要设计音频的功能或区域]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---

如果未提供参数，输出使用指南并退出，不生成任何代理：
> 用法：`/team-audio [功能或区域]` — 指定要设计音频的功能或区域（例如 `combat`、`main menu`、`forest biome`、`boss encounter`）。此处不要使用 `AskUserQuestion`；直接输出指南。

当此技能被调用并带有参数时，通过结构化流程编排音频团队。

**决策点：** 在每个步骤转换时，使用 `AskUserQuestion` 将子代理的提案作为可选选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签捕获决策。用户必须批准后才能进入下一步。

1. **读取参数**，获取目标功能或区域（例如 `combat`、`main menu`、`forest biome`、`boss encounter`）。

2. **收集上下文**：
   - 读取 `design/gdd/` 中该功能的相关设计文档
   - 如果存在，读取 `design/gdd/sound-bible.md` 中的音效圣经
   - 读取 `assets/audio/` 中现有的音频资产列表
   - 读取该区域现有的音效设计文档

## 如何委派

使用 Task 工具生成每个团队成员作为子代理：
- `subagent_type: audio-director` — 声音特性、情感基调、音频调色板
- `subagent_type: sound-designer` — 音效规格、音频事件、混音组
- `subagent_type: technical-artist` — 音频中间件、总线结构、内存预算
- `subagent_type: [主引擎专家]` — 验证引擎的音频集成模式
- `subagent_type: gameplay-programmer` — 音频管理器、游戏触发器、自适应音乐

始终在每个代理的提示中提供完整上下文（功能描述、现有音频资产、设计文档引用）。

3. **按顺序编排音频团队**：

### 步骤 1：音频指导 (audio-director)
生成 `audio-director` 代理以：
- 定义此功能/区域的声音特性
- 指定情感基调和音频调色板
- 设定音乐方向（自适应层、分轨、过渡）
- 定义音频优先级和混音目标
- 建立任何自适应音频规则（战斗强度、探索、紧张感）

### 步骤 2：音效设计和音频无障碍 (并行)
生成 `sound-designer` 代理以：
- 为每个音频事件创建详细的音效规格
- 定义音效类别（环境音、UI、游戏玩法、音乐、对话）
- 指定每个音效的参数（音量范围、音高变化、衰减）
- 规划带触发条件的音频事件列表
- 定义混音组和闪避规则

并行生成 `accessibility-specialist` 代理以：
- 识别哪些音频事件承载关键游戏信息（受到伤害、敌人接近、目标完成），需要为听障玩家提供视觉替代方案
- 指定字幕要求：哪些音频事件需要字幕、文本格式、屏幕显示时长
- 检查没有游戏状态仅通过音频传达（所有状态必须有视觉回退）
- 审查音频事件列表，查找可能对听觉敏感玩家造成问题的事件（高频警报、突然的大音量事件）
- 输出：集成到音频事件规格中的音频无障碍要求列表

### 步骤 3：技术实现 (并行)
生成 `technical-artist` 代理以：
- 设计音频中间件集成（Wwise/FMOD/原生）
- 定义音频总线结构和路由
- 指定每个平台的音频资产内存预算
- 规划流式加载 vs 预加载资产策略
- 设计任何音频响应式视觉效果

并行生成**主引擎专家**（来自 `.Codex/docs/technical-preferences.md` 引擎专家）以验证集成方法：
- 提议的音频中间件集成是否符合引擎惯用法？（例如 Godot 的内置 AudioStreamPlayer vs FMOD、Unity 的 Audio Mixer vs Wwise、Unreal 的 MetaSounds vs FMOD）
- 是否有应该使用的引擎特定音频节点/组件模式？
- 固定引擎版本中是否有影响集成计划的已知音频系统变更？
- 输出：引擎音频集成说明，与 technical-artist 的计划合并

如果未配置引擎，跳过专家生成。

### 步骤 4：代码集成 (gameplay-programmer)
生成 `gameplay-programmer` 代理以：
- 实现音频管理器系统或审查现有系统
- 将音频事件连接到游戏触发器
- 实现自适应音乐系统（如果指定）
- 设置音频遮挡/混响区域
- 为音频事件触发器编写单元测试

4. **编译音频设计文档**，合并所有团队输出。

5. **保存到** `design/gdd/audio-[feature].md`。

6. **输出摘要**，包括：音频事件数量、估计资产数量、实现任务以及团队成员之间的任何未决问题。

结论：**COMPLETE** — 音频设计文档已生成，团队流程已完成。

如果流程因未解决的依赖项而停止（例如关键的无障碍缺口或用户未解决的缺失 GDD）：

结论：**BLOCKED** — [原因]

## 文件写入协议

所有文件写入（音频设计文档、音效规格、实现文件）都委派给通过 Task 生成的子代理。每个子代理执行"我可以写入 [路径] 吗？"协议。此编排器不直接写入文件。

## 后续步骤

- 在实现开始前与 audio-director 审查音频设计文档。
- 设计批准后使用 `/dev-story` 实现音频管理器和事件系统。
- 音频资产创建后运行 `/asset-audit` 以验证命名和格式合规性。

## 错误恢复协议

如果任何生成的代理（通过 Task）返回 BLOCKED、错误或无法完成：

1. **立即浮现**：在继续依赖阶段之前向用户报告"[AgentName]: BLOCKED — [原因]"
2. **评估依赖关系**：检查被阻止的代理的输出是否为后续阶段所需。如果是，在没有用户输入的情况下不要越过该依赖点。
3. **通过 AskUserQuestion 提供选项**，包括：
   - 跳过此代理并在最终报告中注明缺口
   - 以更窄的范围重试
   - 在此停止并首先解决阻塞问题
4. **始终生成部分报告** — 输出已完成的任何内容。永远不要因为一个代理被阻止而丢弃工作。

常见阻塞原因：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实现；先运行 `/architecture-decision`
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 和故事之间的指令冲突 → 浮现冲突，不要猜测
