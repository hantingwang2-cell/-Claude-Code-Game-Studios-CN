# 协作式会话示例

本目录包含真实、端到端的会话记录示例，展示 Game Studio Agent Architecture 在实际使用中的工作方式。每个示例都演示了**协作式工作流 (collaborative workflow)**：代理会先提问、给出选项，并等待用户批准，而不是自主生成内容。

---

## 可视化参考

**第一次接触这套系统？从这里开始：**
[Skill Flow Diagrams](skill-flow-diagrams.md) —— 展示全部 7 个阶段以及各个技能如何串联的可视化流程图。

---

## 📚 **可用示例**

### 核心工作流

### [Skill Flow Diagrams](skill-flow-diagrams.md)
**类型：** 可视化参考
**复杂度：** 全部级别

完整流水线总览（从零到发布），以及以下内容的详细链路图：
design-system、故事项生命周期、UX 流水线，以及棕地项目 onboarding。
**如果你想先理解整个系统是如何拼接起来的，就从这里开始。**

---

### [会话：使用 /design-system 编写 GDD](session-design-system-skill.md)
**类型：** 设计（技能驱动）
**技能：** `/design-system`
**时长：** 约 60 分钟（14 轮）
**复杂度：** 中等

**场景：**
开发者在 `/map-systems` 生成系统索引后，运行 `/design-system movement`。该技能会从游戏概念和依赖 GDD 中加载上下文，先执行技术可行性预检查，然后逐节引导完成 GDD 的全部 8 个部分——每一节都先起草、审批并写入磁盘，再进入下一节。

**关键时刻：**
- 技术可行性预检查发现 Jolt physics 默认变更（Godot 4.6）
- 增量写入：每一节一经批准就立即落盘
- 会话在第 5 节期间崩溃 → 代理从第一个空白小节继续恢复
- 在“Dependencies”部分识别出依赖信号（stamina、inventory）
- 以明确交接结束：“在下一个系统开始前运行 `/design-review`”

**你将学到：**
- `/design-system` 与直接让代理“写一份 GDD”有何不同
- 为什么逐节循环可以避免 30k token 的上下文膨胀
- 为什么增量文件写入能在会话崩溃后保住进度
- 该技能如何暴露下游依赖契约

---

### [会话：完整故事项生命周期](session-story-lifecycle.md)
**类型：** 完整工作流
**技能：** `/story-readiness` → implementation → `/story-done`
**时长：** 约 50 分钟（13 轮）
**复杂度：** 中等

**场景：**
开发者从冲刺待办中领取一个故事项。`/story-readiness` 在任何代码编写开始前就发现了一个翻滚方向上的歧义。实现完成后，`/story-done` 校验了 9 条验收标准，识别出 2 条延期标准（inventory 尚未集成），并附注关闭该故事项。

**关键时刻：**
- `/story-readiness` 在第 2 轮发现规格歧义 —— 在实现开始前解决
- ADR 状态检查：如果 ADR 仍为 Proposed，该故事项将被 BLOCKED
- Manifest 版本检查：确认该故事项的指导内容未偏离当前架构
- 当集成暂时不可行时，被延期的标准会被跟踪，而不会丢失
- 在故事项关闭时更新 `sprint-status.yaml`，并自动暴露下一个可执行故事项

**你将学到：**
- 为什么 `/story-readiness` 能防止实现后期才暴露的歧义
- 延期标准是如何运作的（COMPLETE WITH NOTES vs. BLOCKED）
- TR-ID 引用如何避免误报偏差标记
- 从 backlog → 实现完成 → 关闭的完整闭环

---

### [会话：阶段门检查与阶段切换](session-gate-check-phase-transition.md)
**类型：** 阶段门
**技能：** `/gate-check`
**时长：** 约 20 分钟（7 轮）
**复杂度：** 低

**场景：**
开发者完成了 Systems Design 阶段，并运行 `/gate-check` 以推进到下一阶段。检查结果显示，全部 6 份 MVP GDD 已完成，交叉评审通过，但存在一项低严重度问题。阶段门通过，`stage.txt` 被更新，代理随后给出一份针对 Technical Setup 的具体有序清单。

**关键时刻：**
- 阶段门会校验工件是否存在，**以及**内部完整性（每份 GDD 是否都有 8 个部分）
- CONCERNS ≠ FAIL：低严重度的交叉评审问题不会导致门禁失败
- 更新 `stage.txt` 会改变 `/help`、`/sprint-status` 以及后续所有技能所见到的阶段状态
- 代理会将交叉评审中的问题转化为一个下一步应撰写的具体 ADR
- 下一阶段清单是具体且有顺序的，而不是泛泛而谈

**你将学到：**
- 阶段门检查实际校验的内容是什么（而不只是“文件在不在”）
- PASS / CONCERNS / FAIL 判定是如何运作的
- 为什么 `stage.txt` 是阶段跟踪的权威来源
- 阶段切换之后会发生哪些变化

---

### [会话：UX 流水线 —— /ux-design → /ux-review → /team-ui](session-ux-pipeline.md)
**类型：** UX 设计流水线
**技能：** `/ux-design`、`/ux-review`、`/team-ui`
**时长：** 约 90 分钟（16 轮）
**复杂度：** 中高

**场景：**
开发者正在设计 HUD 和 inventory 界面。`/ux-design` 会读取玩家旅程和 GDD，以玩家情绪状态为基础来做设计决策。`/ux-review` 发现了一个阻塞性的无障碍缺口（拖放没有键盘替代方案），以及一个建议级的色盲问题。修复完成后，`/team-ui` 接收交接。

**关键时刻：**
- HUD 设计理念选择（diegetic vs. persistent vs. tactical）基于生存类游戏的惯例
- `/ux-review` 会区分 BLOCKING（阻止交接）与 ADVISORY（可在视觉打磨阶段修复）
- 无障碍问题在实现前就被发现，而不是拖到 QA 阶段
- 键盘替代方案在一轮内补上；复审重新运行并通过
- `/team-ui` 在开始视觉设计前，会检查是否已有通过的 `/ux-review`

**你将学到：**
- `/ux-design` 如何利用玩家旅程上下文为 UI 决策提供依据
- `/ux-review` 实际会检查什么（而不只是“有没有一份规格文档”）
- HUD 文档（`design/ux/hud.md`）与逐屏规格之间的区别
- 无障碍问题在设计阶段与实现阶段分别如何处理

---

### [会话：使用 /adopt 进行棕地项目 onboarding](session-adopt-brownfield.md)
**类型：** 棕地项目接入
**技能：** `/adopt`
**时长：** 约 30 分钟（8 轮）
**复杂度：** 低到中等

**场景：**
开发者已经有 3 个月的现存代码和粗略设计笔记，但它们都不符合正确格式。`/adopt` 会审计格式合规性（而不只是文件是否存在），按严重程度分类出 4 个缺口，制定一份有顺序的 7 步迁移计划，并立即修复其中的 BLOCKING 缺口（缺少 systems index），方法是从代码库中推导生成。

**关键时刻：**
- FORMAT 审计会区分“文件存在”与“文件具有要求的内部结构”
- 识别出 BLOCKING 缺口：缺少 systems index 会阻止 4 个以上的技能运行
- 迁移计划按顺序排列：先阻塞项，再高优先级，再中优先级
- Systems index 从代码结构中自举生成 —— 棕地代码本身就包含答案
- retrofit 模式 vs. 新编写：`/design-system retrofit` 会补齐缺口而不是覆盖重写

**你将学到：**
- `/adopt` 与 `/project-stage-detect` 的区别
- 格式合规性是如何检查的（识别章节结构，而不只是检查文件是否存在）
- 棕地项目如何在不丢失现有工作的前提下完成 onboarding
- 什么时候该用 retrofit 模式，什么时候该完整重写

---

### 基础示例

### [会话：设计 Crafting System](session-design-crafting-system.md)
**类型：** 设计
**代理：** game-designer
**时长：** 约 45 分钟（12 轮）
**复杂度：** 中等

**场景：**
独立开发者需要设计一个 crafting system，以支撑 Pillar 2（“通过实验实现涌现式发现”）。代理会通过问答引导需求，给出 3 个包含博弈设计分析的设计选项，吸收用户修改意见，并在每一步都获得批准的前提下迭代起草 GDD。

**关键协作时刻：**
- 代理一开始就提出 5 个澄清问题
- 给出 3 个明确不同的方案，附带优缺点 + MDA 对齐分析
- 用户修改推荐方案后，代理立即吸收并调整
- 主动指出边界情况（“如果是非配方组合怎么办？”）
- 每个 GDD 小节都先展示给用户批准，再进入下一节
- 创建文件前明确询问“May I write to [file]?”

**你将学到：**
- 设计类代理如何围绕目标、约束、参考进行提问
- 如何基于游戏设计理论（MDA、SDT、Bartle）呈现选项
- 如何逐节迭代草稿
- 何时应委派给 specialist（systems-designer、economy-designer）

---

### [会话：实现 Combat Damage Calculation](session-implement-combat-damage.md)
**类型：** 实现
**代理：** gameplay-programmer
**时长：** 约 30 分钟（10 轮）
**复杂度：** 低到中等

**场景：**
用户已经有一份完整设计文档，希望实现伤害计算。代理会先读取规格，识别出 7 个歧义/缺口，提出澄清问题，提交待批准的架构方案，按规则约束完成实现，并主动补写测试。

**关键协作时刻：**
- 代理先读取设计文档，再识别出 7 个规格歧义
- 实现前先给出带代码示例的架构方案
- 用户要求更强的类型安全，代理据此细化并重新提案
- 规则检查发现问题（硬编码数值），代理透明修复
- 按照验证驱动开发原则主动编写测试
- 代理提供下一步选项，而不是擅自假定后续动作

**你将学到：**
- 实现类代理在编码前如何澄清规格
- 如何用代码示例为架构方案争取批准
- 规则如何自动执行标准
- 如何处理规格缺口（先问，不猜）
- 验证驱动开发（用测试证明它有效）

---

### [会话：范围危机 —— 战略决策制定](session-scope-crisis-decision.md)
**类型：** 战略决策
**代理：** creative-director
**时长：** 约 25 分钟（8 轮）
**复杂度：** 高

**场景：**
独立开发者面临危机：Alpha 里程碑还剩 2 周，crafting system 还需要 3 周，而投资人演示成败攸关。creative director 会先收集上下文，正确界定问题，给出 3 个带有真实权衡分析的战略选项，提出推荐但把最终决定权交给用户，然后用 ADR 和 demo script 记录该决策。

**关键协作时刻：**
- 代理在提出解决方案前先读取上下文文档
- 提出 5 个问题以理解决策约束
- 正确界定决策（利害关系是什么、评估标准是什么）
- 给出 3 个方案，并附带风险分析与历史先例
- 做出明确推荐，但同时明确说明：“this is your call”
- 记录决策，并提供 demo script 支持用户后续执行

**你将学到：**
- 领导类代理如何界定战略决策问题
- 如何通过权衡分析呈现选项
- 如何在建议中运用游戏开发先例与理论
- 如何记录决策（ADR）
- 如何将决策级联传播到受影响的部门

---

### [逆向文档化工作流](reverse-document-workflow-example.md)
**类型：** 棕地项目文档化
**代理：** game-designer
**时长：** 约 20 分钟
**复杂度：** 低

**场景：**
开发者已经做出了一个 skill tree system，但从未编写设计文档。代理会读取代码、推断设计意图、针对含糊决策提出澄清问题，并产出一份补写式 GDD。

---

## 🎯 **这些示例展示了什么**

所有示例都遵循**协作式工作流模式：**

```
Question → Options → Decision → Draft → Approval
```

> **注意：** 这些示例以对话文本形式展示协作模式。
> 在实际使用中，代理现在会在决策点使用 `AskUserQuestion` 工具，
> 以结构化选项选择器（含 label、description 和 multi-select）来呈现方案。
> 其模式是 **Explain → Capture**：代理先在对话中解释分析过程，
> 然后再通过结构化 UI 选择器收集用户决策。

### ✅ **示例中体现的协作行为：**

1. **代理会先问，而不是先假设**
   - 设计类代理会询问目标、约束、参考
   - 实现类代理会澄清规格中的歧义
   - 领导类代理会先获取完整上下文，再给出建议

2. **代理呈现选项，而不是下命令**
   - 提供 2-4 个选项，并说明优缺点
   - 推理基于理论、先例和项目支柱
   - 会给出推荐，但由用户决策

3. **代理先展示工作内容，再最终定稿**
   - 设计草稿逐节展示
   - 架构提案在实现前先展示
   - 战略分析在决策前先呈现

4. **代理在写文件前会先征得批准**
   - 使用 Write/Edit 工具前会明确询问“May I write to [file]?”
   - 多文件改动会先列出所有受影响文件
   - 只有用户说“Yes”后才会创建文件

5. **代理会基于反馈迭代**
   - 用户修改意见会被立即吸收
   - 当用户改变推荐方案时，代理不会有防御性
   - 当用户优化了代理建议时，会明确表示认可

---

## 📖 **如何使用这些示例**

### 对新用户：
请在第一次会话前先阅读这些示例。它们能帮助你建立对代理工作方式的真实预期：
- 代理是顾问，不是自主执行者
- 所有创意/战略决策都由你来做
- 代理提供的是专业指导和方案选项

### 想理解特定工作流时：
- **第一次接触这套系统？** → 先读 skill-flow-diagrams.md
- **第一次运行 /design-system？** → 读 session-design-system-skill.md
- **准备领取一个故事项？** → 读 session-story-lifecycle.md
- **准备结束一个阶段？** → 读 session-gate-check-phase-transition.md
- **准备开始 UI 工作？** → 读 session-ux-pipeline.md
- **已经有一个现存项目？** → 读 session-adopt-brownfield.md
- **正在设计一个系统（代理驱动）？** → 读 session-design-crafting-system.md
- **正在实现代码？** → 读 session-implement-combat-damage.md
- **需要做战略决策？** → 读 session-scope-crisis-decision.md

### 用于培训时：
如果你要教别人使用这套系统，可以逐轮带他过一遍示例，重点展示：
- 什么才是好的提问
- 如何评估给出的选项
- 何时该批准，何时该要求修改
- 如何在借助 AI 专业能力的同时，仍然保持创意控制权

---

## 🔍 **所有示例中的共通模式**

### 第 1-2 轮：**先理解，再行动**
- 代理读取上下文（设计文档、规格、约束）
- 代理提出澄清问题
- 不做假设，也不猜测

### 第 3-5 轮：**带着推理呈现选项**
- 2-4 个明确不同的方案
- 每个方案的优缺点
- 支撑分析的理论/先例
- 给出推荐，但把决策留给用户

### 第 6-8 轮：**迭代草稿**
- 增量展示工作内容
- 立即吸收反馈
- 主动指出边界情况或歧义

### 第 9-10 轮：**批准与完成**
- “May I write to [file]?”
- 用户：“Yes”
- 代理写入文件
- 代理提供下一步建议（tests、review、integration）

---

## 🚀 **亲自试试看**

读完这些示例后，可以试试这个练习：

1. 选一个你的游戏系统（combat、inventory、progression 等）
2. 请相关代理来设计或实现它
3. 观察代理是否做到：
   - ✅ 一开始先提出澄清问题
   - ✅ 给出带推理的选项
   - ✅ 在最终定稿前展示草稿
   - ✅ 写文件前先请求批准

如果代理跳过了其中任意一步，就提醒它：
> "Please follow the collaborative protocol from docs/COLLABORATIVE-DESIGN-PRINCIPLE.md"

---

## 📝 **其他资源**

- **完整原则文档：** [docs/COLLABORATIVE-DESIGN-PRINCIPLE.md](../COLLABORATIVE-DESIGN-PRINCIPLE.md)
- **工作流指南：** [docs/WORKFLOW-GUIDE.md](../WORKFLOW-GUIDE.md)
- **代理名册：** [.claude/docs/agent-roster.md](../../.claude/docs/agent-roster.md)
- **CLAUDE.md（协作协议）：** [CLAUDE.md](../../CLAUDE.md#collaboration-protocol)
