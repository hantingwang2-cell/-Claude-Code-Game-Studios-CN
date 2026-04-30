# Claude Code 游戏工作室 -- 完整工作流指南

> **如何使用 Agent Architecture 从零到一款已发售游戏。**
>
> 本指南会带你走完游戏开发的每个阶段，使用
> 48-agent system、68 条 slash 命令和 12 个自动化 hook。它假设你
> 已安装 Claude Code，并且在项目根目录下工作。
>
> 这个流水线有 7 个阶段。每个阶段都有一个正式的阶段门检查（`/gate-check`）
>，在进入下一阶段前必须通过。权威的阶段顺序定义在 `.claude/docs/workflow-catalog.yaml`
> 中，并由 `/help` 读取。

---

## 目录

1. [快速开始](#quick-start)
2. [阶段 1：概念](#phase-1-concept)
3. [阶段 2：系统设计](#phase-2-systems-design)
4. [阶段 3：技术准备](#phase-3-technical-setup)
5. [阶段 4：前期制作](#phase-4-pre-production)
6. [阶段 5：制作](#phase-5-production)
7. [阶段 6：打磨](#phase-6-polish)
8. [阶段 7：发布](#phase-7-release)
9. [横切关注点](#cross-cutting-concerns)
10. [附录 A：代理快速参考](#appendix-a-agent-quick-reference)
11. [附录 B：Slash 命令快速参考](#appendix-b-slash-command-quick-reference)
12. [附录 C：常见工作流](#appendix-c-common-workflows)

---

## 快速开始

### 你需要准备什么

开始之前，请确保你有：

- **Claude Code** 已安装并可正常工作
- **Git**，Windows 上使用 Git Bash，或在 Mac/Linux 上使用标准终端
- **jq**（可选但推荐 -- 如果缺失，hooks 会回退到 `grep`）
- **Python 3**（可选 -- 某些 hook 会用它做 JSON 校验）

### 第 1 步：克隆并打开

```bash
git clone <repo-url> my-game
cd my-game
```

### 第 2 步：运行 /start

如果这是你的第一次会话：

```
/start
```

这个引导式上手会询问你当前处于什么状态，并将你路由到正确的阶段：

- **路径 A** -- 还没有任何想法：路由到 `/brainstorm`
- **路径 B** -- 想法比较模糊：带 seed 路由到 `/brainstorm`
- **路径 C** -- 概念清晰：路由到 `/setup-engine` 和 `/map-systems`
- **路径 D1** -- 现有项目，产物很少：正常流程
- **路径 D2** -- 现有项目，已有 GDD/ADR：先运行 `/project-stage-detect`
  然后运行 `/adopt` 做棕地项目迁移

### 第 3 步：验证 Hook 是否正常工作

开启一个新的 Claude Code 会话。你应该会看到 `session-start.sh`
hook 的输出：

```
=== Claude Code 游戏工作室 -- 会话上下文 ===
分支: main
最近提交:
  abc1234 初始提交
===================================
```

如果你看到了这些，说明 hooks 正常工作。如果没有，请检查
`.claude/settings.json`，确认你的操作系统对应的 hook 路径正确。

### 第 4 步：随时寻求帮助

在任何时候都可以运行：

```
/help
```

这会读取 `production/stage.txt` 中你当前的阶段，检查哪些产物已存在，
并准确告诉你下一步该做什么。它会区分必须执行的下一步和可选机会。

### 第 5 步：创建目录结构

目录会按需创建。系统期望如下布局：

```
src/                  # 游戏源代码
  core/               # 引擎/框架代码
  gameplay/           # 游戏玩法系统
  ai/                 # AI 系统
  networking/         # 多人游戏代码
  ui/                 # UI 代码
  tools/              # 开发工具
assets/               # 游戏资源
  art/                # 精灵、模型、纹理
  audio/              # 音乐、音效
  vfx/                # 粒子特效
  shaders/            # 着色器文件
  data/               # JSON 配置/数值平衡数据
design/               # 设计文档
  gdd/                # 游戏设计文档
  narrative/          # 故事、设定、对白
  levels/             # 关卡设计文档
  balance/            # 平衡表和数据
  ux/                 # UX 规范
docs/                 # 技术文档
  architecture/       # 架构决策记录
  api/                # API 文档
  postmortems/        # 事后复盘
tests/                # 测试套件
prototypes/           # 一次性原型
production/           # 冲刺计划、里程碑、发布
  sprints/
  milestones/
  releases/
  epics/              # 史诗项和故事项文件（来自 /create-epics + /create-stories）
  playtests/          # 游戏试玩测试报告
  session-state/      # 短生命周期会话状态（gitignored）
  session-logs/       # 会话审计轨迹（gitignored）
```

> **提示：** 你不需要在第一天就创建这些全部目录。随着你进入需要它们的阶段，再创建相应目录即可。重要的是，当你创建它们时要遵循这个结构，因为**规则系统**会基于文件路径强制执行标准。`src/gameplay/` 里的代码会应用 gameplay 规则，`src/ai/` 里的代码会应用 AI 规则，依此类推。

---

## 阶段 1：概念

### 本阶段会发生什么

你会从“没有想法”或“想法模糊”过渡到一份结构化的游戏概念文档，其中定义了支柱和玩家旅程。在这里你要弄清楚**你在做什么**以及**为什么**。

### 阶段 1 流水线

```
/brainstorm  -->  game-concept.md  -->  /design-review  -->  /setup-engine
     |                                        |                    |
     v                                        v                    v
  10 个概念      带有支柱、MDA、           概念文档的           通过
  MDA 分析       核心循环、USP             验证                 technical-preferences.md
  玩家动机       的概念文档                                      锁定引擎
                                                                   |
                                                                   v
                                                             /map-systems
                                                                   |
                                                                   v
                                                            systems-index.md
                                                            （所有系统、依赖、
                                                             优先级层级）
```

### 第 1.1 步：使用 /brainstorm 进行头脑风暴

这是你的起点。运行头脑风暴技能：

```
/brainstorm
```

或者带一个类型提示：

```
/brainstorm roguelike deckbuilder
```

**会发生什么：** 头脑风暴技能会用专业工作室技术，引导你完成一个协作式的 6 阶段创意流程：

1. 询问你的兴趣、主题和约束
2. 生成 10 个概念种子，并做 MDA（Mechanics, Dynamics, Aesthetics）分析
3. 你挑选 2-3 个最喜欢的进行深度分析
4. 执行玩家动机映射和受众定位
5. 你选择最终胜出概念
6. 将其正式写入 `design/gdd/game-concept.md`

概念文档包括：

- 电梯式简介（一句话）
- 核心幻想（玩家想象自己在做什么）
- MDA 拆解
- 目标受众（Bartle 类型、人口统计）
- 核心循环图
- 独特卖点
- 可比作品与差异化
- 游戏支柱（3-5 个不可妥协的设计价值）
- 反支柱（游戏刻意避免的内容）

### 第 1.2 步：复审概念（可选但推荐）

```
/design-review design/gdd/game-concept.md
```

在继续之前，验证结构和完整性。

### 第 1.3 步：选择你的引擎

```
/setup-engine
```

或者指定一个引擎：

```
/setup-engine godot 4.6
```

**`/setup-engine` 的作用：**

- 用命名约定、性能预算和引擎特定默认值填充 `.claude/docs/technical-preferences.md`
- 检测知识缺口（引擎版本比 LLM 训练数据更新）并建议对照 `docs/engine-reference/`
- 在 `docs/engine-reference/` 中创建版本锁定的参考文档

**这很重要的原因：** 一旦你设定了引擎，系统就知道该使用哪些引擎专项代理。如果你选择 Godot，像 `godot-specialist`、`godot-gdscript-specialist` 和 `godot-shader-specialist`
这样的代理就会成为你的首选专家。

### 第 1.4 步：把概念拆解成系统

在编写单个 GDD 之前，先枚举你的游戏需要的所有系统：

```
/map-systems
```

这会创建 `design/gdd/systems-index.md` -- 一份主追踪文档，它：

- 列出游戏需要的每个系统（战斗、移动、UI 等）
- 映射系统之间的依赖关系
- 分配优先级层级（MVP、Vertical Slice、Alpha、Full Vision）
- 决定设计顺序（Foundation > Core > Feature > Presentation > Polish）

在进入阶段 2 之前，这一步是**必需的**。来自 155 份游戏事后复盘的研究证实，跳过系统枚举会让制作成本高出 5-10 倍。

### 阶段 1 阶段门

```
/gate-check concept
```

**通过要求：**

- `technical-preferences.md` 中已配置引擎
- `design/gdd/game-concept.md` 存在且包含支柱
- `design/gdd/systems-index.md` 存在且包含依赖排序

**判定：** PASS / CONCERNS / FAIL。CONCERNS 视为可通过，但要承认风险。FAIL 会阻止推进。

---

## 阶段 2：系统设计

### 本阶段会发生什么

你会创建所有定义游戏如何运作的设计文档。此时还不会写任何代码 -- 这完全是设计工作。系统索引中识别出的每个系统都会拥有自己的 GDD，按章节逐步编写、分别审查，然后所有 GDD 再做一次一致性交叉检查。

### 阶段 2 流水线

```
/map-systems next  -->  /design-system  -->  /design-review
       |                     |                     |
       v                     v                     v
  从 systems-index     逐段 GDD 编写          验证 8 个
  选择下一个系统       （增量写入）           必需章节
                       APPROVED/NEEDS REVISION
       |
       |  （对每个 MVP 系统重复）
       v
/review-all-gdds
       |
       v
  跨 GDD 一致性 + 设计理论审查
  PASS / CONCERNS / FAIL
```

### 第 2.1 步：编写系统 GDD

按依赖顺序，使用引导式工作流设计每个系统：

```
/map-systems next
```

这会选出优先级最高、尚未设计的系统，并交给 `/design-system`，后者会引导你逐段创建该系统的 GDD。

你也可以直接设计某个特定系统：

```
/design-system combat-system
```

**`/design-system` 的作用：**

1. 读取你的游戏概念、系统索引，以及任何上游/下游 GDD
2. 运行技术可行性预检查（领域映射 + 可行性简报）
3. 一次引导你完成 8 个必需 GDD 章节中的每一章
4. 每一章遵循：Context > Questions > Options > Decision > Draft > Approval > Write
5. 每一章在批准后立即写入文件（可抵御崩溃）
6. 标记与现有已批准 GDD 的冲突
7. 按类别路由到专项代理（systems-designer 负责数学，economy-designer 负责经济，narrative-director 负责故事系统）

**8 个必需 GDD 章节：**

| # | 章节 | 写什么 |
|---|---------|---------------|
| 1 | **Overview** | 系统的一段摘要 |
| 2 | **Player Fantasy** | 玩家使用这个系统时会想象/感受到什么 |
| 3 | **Detailed Rules** | 无歧义的机械规则 |
| 4 | **Formulas** | 每一个计算，包含变量定义和范围 |
| 5 | **Edge Cases** | 奇怪情况会发生什么？明确解决。 |
| 6 | **Dependencies** | 这个系统与哪些其他系统连接（双向） |
| 7 | **Tuning Knobs** | 设计师可以安全调整哪些数值，以及安全范围 |
| 8 | **Acceptance Criteria** | 你如何测试它是否工作？具体、可测量。 |

另外还有一个 **Game Feel** 章节：手感参考、输入响应（ms/帧）、动画手感目标（startup/active/recovery）、命中感瞬间、重量感配置。

### 第 2.2 步：复审每个 GDD

在下一个系统开始之前，先验证当前这个：

```
/design-review design/gdd/combat-system.md
```

检查 8 个章节是否完整、公式是否清晰、边界情况是否解决、依赖是否双向、验收标准是否可测试。

**判定：** APPROVED / NEEDS REVISION / MAJOR REVISION。只有 APPROVED 的 GDD 才应继续推进。

### 第 2.3 步：无需完整 GDD 的小改动

对于调整、少量新增或不值得写完整 GDD 的微调：

```
/quick-design "在侧后方攻击时增加 10% 伤害加成"
```

这会在 `design/quick-specs/` 下创建一份轻量级规范，而不是完整的 8 章节 GDD。可用于数值调优、数字变更和小型补充。

### 第 2.4 步：GDD 跨文档一致性审查

在所有 MVP 系统 GDD 都各自通过后：

```
/review-all-gdds
```

它会同时读取所有 GDD，并运行两个分析阶段：

**阶段 1 -- 跨 GDD 一致性：**
- 依赖是否双向（A 引用了 B，B 是否引用了 A？）
- 系统之间的规则冲突
- 指向重命名或已移除系统的过期引用
- 责任归属冲突（两个系统声称同一职责）
- 公式范围兼容性（系统 A 的输出是否适合系统 B 的输入？）
- 验收标准交叉核查

**阶段 2 -- 设计理论（游戏设计整体性）：**
- 竞争性进程循环（两个系统是否争抢同一奖励空间？）
- 认知负荷（同一时间是否有超过 4 个活跃系统？）
- 主导策略（某种方式是否让其他方式全部失去意义？）
- 经济循环分析（来源和消耗是否平衡？）
- 各系统之间的难度曲线一致性
- 支柱对齐和反支柱违规
- 玩家幻想一致性

**输出：** `design/gdd/gdd-cross-review-[date].md`，附带判定结果。

### 第 2.5 步：叙事设计（如适用）

如果你的游戏有故事、设定或对白，这一阶段就要构建它：

1. **世界构建** -- 使用 `world-builder` 定义派系、历史、地理和世界规则
2. **故事结构** -- 使用 `narrative-director` 设计故事弧、角色弧和叙事节拍
3. **角色表** -- 使用 `narrative-character-sheet.md` 模板

### 阶段 2 阶段门

```
/gate-check systems-design
```

**通过要求：**

- `systems-index.md` 中所有 MVP 系统都具有 `Status: Approved`
- 每个 MVP 系统都有经过审查的 GDD
- 跨 GDD 审查报告存在（`design/gdd/gdd-cross-review-*.md`）
  且判定为 PASS 或 CONCERNS（不能是 FAIL）

---

## 阶段 3：技术准备

### 本阶段会发生什么

你会做出关键技术决策，把它们记录为架构决策记录（ADR），通过审查进行验证，并产出一份控制清单，让程序员得到扁平、可执行的规则。你还会建立 UX 基础。

### 阶段 3 流水线

```
/create-architecture  -->  /architecture-decision (x N)  -->  /architecture-review
        |                          |                                   |
        v                          v                                   v
  总体架构文档            每项决策的 ADR                验证完整性、
  覆盖所有系统            位于 docs/architecture/       依赖顺序、
  以及系统边界            adr-*.md                     引擎兼容性
                                                                      |
                                                                      v
                                                         /create-control-manifest
                                                                      |
                                                                      v
                                                         扁平化程序员规则
                                                         docs/architecture/
                                                         control-manifest.md
        本阶段还包括：
        -------------------
        /ux-design  -->  /ux-review
        无障碍要求文档
        交互模式库
```

### 第 3.1 步：总体架构文档

```
/create-architecture
```

在 `docs/architecture/architecture.md` 中创建总体架构文档，覆盖系统边界、数据流和集成点。

### 第 3.2 步：架构决策记录（ADR）

针对每一个重要技术决策：

```
/architecture-decision "NPC AI 的状态机还是行为树"
```

**会发生什么：** 该技能会引导你创建一份 ADR，包含：
- 背景和决策驱动因素
- 所有选项及其优缺点和引擎兼容性
- 所选方案及其理由
- 后果（正面、负面、风险）
- 依赖关系（Depends On、Enables、Blocks、Ordering Note）
- 已解决的 GDD 要求（通过 TR-ID 关联）

ADR 具有生命周期：Proposed > Accepted > Superseded/Deprecated。

**在阶段门检查前，至少需要 3 份 Foundation 层 ADR。**

**已有 ADR 的回填：** 如果你在棕地项目中已经有 ADR：

```
/architecture-decision retrofit docs/architecture/adr-005.md
```

这会检测缺失了哪些模板章节，并只补上那些内容，绝不会覆盖已有内容。

### 第 3.3 步：架构审查

```
/architecture-review
```

一起验证所有 ADR：
- ADR 依赖关系的拓扑排序（检测环）
- 引擎兼容性验证
- GDD 修订标记（根据 ADR 选择标记需要更新的 GDD 章节）
- TR-ID 注册表维护（`docs/architecture/tr-registry.yaml`）

### 第 3.4 步：控制清单

```
/create-control-manifest
```

将所有已接受的 ADR 转化为一份扁平化的程序员规则表：

```
docs/architecture/control-manifest.md
```

其中包含按代码层组织的 Required patterns、Forbidden patterns 和 Guardrails。后续创建的故事项会嵌入清单版本日期，以便检测过时。

### 第 3.5 步：无障碍要求

使用模板创建 `design/accessibility-requirements.md`。确定一个层级（Basic / Standard / Comprehensive / Exemplary），并填写 4 轴功能矩阵（视觉、运动、认知、听觉）。

这个文档在阶段 3 中是必需的，因为 UX 规范（在阶段 4 编写）会引用这个层级 -- 它是设计前置条件，而不是 UX 交付物。

### 阶段 3 阶段门

```
/gate-check technical-setup
```

**通过要求：**

- `docs/architecture/architecture.md` 存在
- 至少 3 份 ADR 存在且状态为 Accepted
- 架构审查报告存在
- `docs/architecture/control-manifest.md` 存在
- `design/accessibility-requirements.md` 存在

---

## 阶段 4：前期制作

### 本阶段会发生什么

你会为关键界面创建 UX 规范，给风险较高的机制做原型，把设计文档转化为可实现的故事项，规划你的第一个冲刺，并构建一个能证明核心循环好玩的 Vertical Slice。

### 阶段 4 流水线

```
/ux-design  -->  /prototype  -->  /create-epics  -->  /create-stories  -->  /sprint-plan
    |                |                  |                   |                       |
    v                v                  v                   v                       v
  UX 规范       一次性原型        位于 production/      位于 production/         第一个冲刺，包含
  design/ux/    prototypes/       epics/*/EPIC.md      epics/*/story-*.md        已排序的故事项
                 中                （每个模块一个）      （每个行为一个）           production/sprints/
                                                                               sprint-*.md
    |                                                      |
    v                                                      v
 /ux-review                                          /story-readiness
 （在史诗项前验证规范）                               （在领取前验证每个故事项）
                                                           |
                                                           v
                                                       /dev-story
                                                     （实现该故事项，
                                                      路由到正确代理）
                         |
                         v
                   Vertical Slice
                   （可游玩的构建，
                    3 次无引导会话）
```

### 第 4.1 步：为关键界面编写 UX 规范

在编写史诗项之前，先创建 UX 规范，让故事项作者知道有哪些屏幕，以及它们必须支持哪些玩家交互。

**UX 规范：**

```
/ux-design main-menu
/ux-design core-gameplay-hud
```

三种模式：screen/flow、HUD 和交互模式。输出位于 `design/ux/`。每份规范都包括：玩家需求、布局区域、状态、交互图、数据需求、触发事件、无障碍、国际化。

它会读取你在阶段 3 编写的 `accessibility-requirements.md`，以及 `technical-preferences.md` 中的输入方式配置，以驱动无障碍和输入覆盖检查 -- 无需为每个屏幕重复说明这些。

> **提示：** `/design-system` 会为每个有 UI 要求的系统输出一个 📌 UX Flag。把这些标记当作检查清单，用来确定哪些屏幕需要规范。

**交互模式库：**

```
/ux-design interaction-patterns
```

创建 `design/ux/interaction-patterns.md` -- 16 个标准控件以及游戏特定模式（物品栏槽位、技能图标、HUD 条、对话框等），并附带动画和音效标准。

**UX 审查：**

```
/ux-review all
```

验证 UX 规范是否与 GDD 对齐，并符合无障碍层级。输出 APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED 判定。

### 第 4.2 步：给高风险机制做原型

不是所有东西都需要原型。以下情况应该做原型：
- 机制是新的，而且你不确定它是否好玩
- 技术方案有风险，而且你不确定它是否可行
- 两个设计方案看起来都可行，而且你需要切身感受差异

```
/prototype "grappling hook movement with momentum"
```

**会发生什么：** 该技能会与你协作，定义假设、成功标准和最小范围。`prototyper` 代理在一个隔离的 git worktree（`isolation: worktree`）里工作，因此一次性代码不会污染 `src/`。

**关键规则：** `prototype-code` 规则会故意放宽编码标准 -- 硬编码值可以，且不要求测试 -- 但必须附带一份包含假设和发现的 README。

### 第 4.3 步：从设计产物创建史诗项和故事项

```
/create-epics layer: foundation
/create-stories [epic-slug]   # 对每个史诗项重复
/create-epics layer: core
/create-stories [epic-slug]   # 对每个核心史诗项重复
```

`/create-epics` 会读取你的 GDD、ADR 和架构，以定义史诗项范围 -- 每个架构模块一个史诗项。然后 `/create-stories` 会把每个史诗项拆成 `production/epics/[slug]/` 下可实现的故事项文件。每个故事项都嵌入：
- GDD 要求引用（TR-ID，而不是引用原文 -- 保持新鲜）
- ADR 引用（只来自 Accepted ADR；Proposed ADR 会导致 `Status: Blocked`）
- 控制清单版本日期（用于检测过时）
- 引擎特定实现说明
- 来自 GDD 的验收标准

一旦故事项存在，就运行 `/dev-story [story-path]` 实现其中一个 -- 它会自动路由到正确的程序员代理。

### 第 4.4 步：在领取前验证故事项

```
/story-readiness production/stories/combat-damage-calc.md
```

检查：设计完整性、架构覆盖、范围清晰度、完成定义。判定：READY / NEEDS WORK / BLOCKED。

### 第 4.5 步：工作量估算

```
/estimate production/stories/combat-damage-calc.md
```

提供带风险评估的工作量估算。

### 第 4.6 步：规划你的第一个冲刺

```
/sprint-plan new
```

**会发生什么：** `producer` 代理会协助做冲刺规划：
- 询问冲刺目标和可用时间
- 将目标拆成 Must Have / Should Have / Nice to Have 任务
- 识别风险和阻塞
- 创建 `production/sprints/sprint-01.md`
- 填充 `production/sprint-status.yaml`（机器可读的故事项追踪）

### 第 4.7 步：Vertical Slice（硬性阶段门）

在进入制作阶段之前，你必须构建并试玩一个 Vertical Slice：

- 一个完整的端到端核心循环，可从开始玩到结束
- 具有代表性的质量（不是全都占位符）
- 至少在 3 次无引导会话中试玩
- 已写游戏试玩测试报告（`/playtest-report`）

这是一个**硬性阶段门** -- 如果没有真人无引导玩过构建，`/gate-check` 会自动 FAIL。

### 阶段 4 阶段门

```
/gate-check pre-production
```

**通过要求：**

- `design/ux/` 中至少有 1 份已审查的 UX 规范
- 已完成 UX 审查（APPROVED 或 NEEDS REVISION，且记录了风险）
- 至少有 1 个带 README 的原型
- `production/stories/` 中存在故事项文件
- 至少有 1 个冲刺计划
- 至少有 1 份游戏试玩测试报告（Vertical Slice 已在 3+ 次会话中试玩）

---

## 阶段 5：制作

### 本阶段会发生什么

这是核心制作循环。你会按冲刺推进（通常 1-2 周），逐个故事项实现功能，追踪进度，并通过结构化完成审查关闭故事项。这个阶段会重复，直到你的游戏内容完备。

### 阶段 5 流水线（按每个冲刺）

```
/sprint-plan new  -->  /story-readiness  -->  implement  -->  /story-done
       |                     |                    |                |
       v                     v                    v                v
  冲刺已创建            故事项已验证         代码已编写        8 阶段审查：
  sprint-status.yaml    READY 判定          测试通过         验证标准、
  已填充                                                     检查偏差、
                                                              更新故事项状态
       |
       |  （每个故事项重复，直到冲刺完成）
       v
  /sprint-status  （随时可查看 30 行快速快照）
  /scope-check    （如果范围正在扩大）
  /retrospective  （冲刺结束时）
```

### 第 5.1 步：故事项生命周期

制作阶段围绕 **故事项生命周期** 展开：

```
/story-readiness  -->  implement  -->  /story-done  -->  next story
```

**1. 故事项准备：** 在领取故事项之前，先验证它：

```
/story-readiness production/stories/combat-damage-calc.md
```

这会检查设计完整性、架构覆盖、ADR 状态（如果 ADR 仍是 Proposed，则阻塞）、控制清单版本（过时时给出警告）以及范围清晰度。判定：READY / NEEDS WORK / BLOCKED。

**2. 实现：** 与合适的代理协作：

- `gameplay-programmer` 负责 gameplay 系统
- `engine-programmer` 负责核心引擎工作
- `ai-programmer` 负责 AI 行为
- `network-programmer` 负责多人游戏
- `ui-programmer` 负责 UI 代码
- `tools-programmer` 负责开发工具

所有代理都遵循协作协议：他们会读设计文档、提出澄清问题、给出架构选项、获得你的批准，然后实现。

**3. 故事项完成：** 当一个故事项完成时：

```
/story-done production/stories/combat-damage-calc.md
```

这会运行一个 8 阶段完成审查：
1. 查找并读取故事项文件
2. 加载引用的 GDD、ADR 和控制清单
3. 验证验收标准（可自动检查、人工检查、延期检查）
4. 检查 GDD/ADR 偏差（BLOCKING / ADVISORY / OUT OF SCOPE）
5. 提示进行代码审查
6. 生成完成报告（COMPLETE / COMPLETE WITH NOTES / BLOCKED）
7. 更新故事项 `Status: Complete` 并附上完成说明
8. 展示下一个可领取的故事项

审查中发现的技术债务会记录到 `docs/tech-debt-register.md`。

### 第 5.2 步：冲刺追踪

随时查看进度：

```
/sprint-status
```

从 `production/sprint-status.yaml` 读取的 30 行快速快照。

如果范围正在扩大：

```
/scope-check production/sprints/sprint-03.md
```

这会将当前范围与原始计划进行比较，标记范围增加，并建议删减内容。

### 第 5.3 步：内容追踪

```
/content-audit
```

比较 GDD 规定的内容与已实现内容。尽早发现内容缺口。

### 第 5.4 步：设计变更传播

当某个 GDD 在故事项创建后发生变化时：

```
/propagate-design-change design/gdd/combat-system.md
```

它会对 GDD 做 git diff，找到受影响的 ADR，生成影响报告，并引导你做 Superseded/update/keep 决策。

### 第 5.5 步：多系统功能（团队编排）

对于跨多个领域的功能，使用 team 技能：

```
/team-combat "治疗技能，包含 HoT 和净化"
 /team-narrative "第二幕故事内容"
 /team-ui "物品栏界面重设计"
 /team-level "森林地牢关卡"
 /team-audio "战斗音频打磨"
```

每个 team 技能都会协调一个 6 阶段协作工作流：
1. **设计** -- game-designer 提问并给出选项
2. **架构** -- lead-programmer 提出代码结构
3. **并行实现** -- 专家同时工作
4. **集成** -- gameplay-programmer 把一切串起来
5. **验证** -- qa-tester 根据验收标准测试
6. **报告** -- coordinator 汇总状态

编排过程是自动化的，但**决策点仍由你掌握**。

### 第 5.6 步：冲刺回顾和下一冲刺

在冲刺结束时：

```
/retrospective
```

分析计划与完成情况、速度、阻塞，以及可执行改进。

然后规划下一次冲刺：

```
/sprint-plan new
```

### 第 5.7 步：里程碑审查

在里程碑检查点时：

```
/milestone-review "alpha"
```

生成功能完整度、质量指标、风险评估和 go/no-go 建议。

### 阶段 5 阶段门

```
/gate-check production
```

**通过要求：**

- 所有 MVP 故事项完成
- 游戏试玩测试：3 次会话，覆盖新玩家、中期和难度曲线
- 已验证“有趣”假设
- 游戏试玩测试数据中没有困惑循环

---

## 阶段 6：打磨

### 本阶段会发生什么

你的游戏已经功能完备。现在要把它做得更好。这个阶段重点在性能、平衡、无障碍、音频、视觉打磨和游戏试玩测试。

### 阶段 6 流水线

```
/perf-profile  -->  /balance-check  -->  /asset-audit  -->  /playtest-report (x3)
       |                  |                    |                    |
       v                  v                    v                    v
  分析 CPU/GPU      分析公式和数据     验证命名、           覆盖：新玩家、
  内存，优化瓶颈    是否存在           格式、大小           中期、难度曲线
                    断裂的成长曲线

  /tech-debt  -->  /team-polish
       |                |
       v                v
  跟踪并           协调式打磨：
  优先处理         性能 + 美术 +
  技术债项         音频 + UX + QA
```

### 第 6.1 步：性能剖析

```
/perf-profile
```

引导你进行结构化性能剖析：
- 确定目标（FPS、内存、平台）
- 识别按影响排序的瓶颈
- 生成可执行的优化任务，包含代码位置和预期收益

### 第 6.2 步：平衡分析

```
/balance-check assets/data/combat_damage.json
```

分析平衡数据中的统计异常、断裂的成长曲线、退化性策略和经济失衡。

### 第 6.3 步：资源审计

```
/asset-audit
```

验证所有资源的命名约定、文件格式标准和大小预算。

### 第 6.4 步：游戏试玩测试（要求：3 次）

```
/playtest-report
```

生成结构化游戏试玩测试报告。需要 3 次会话，覆盖：
- 新玩家体验
- 中期系统
- 难度曲线

### 第 6.5 步：技术债评估

```
/tech-debt
```

扫描 TODO/FIXME/HACK 注释、代码重复、过度复杂函数、缺失测试和过时依赖。每个条目都会分类并排序。

### 第 6.6 步：协调式打磨

```
/team-polish "combat system"
```

并行协调 4 位专家：
1. 性能优化（performance-analyst）
2. 视觉打磨（technical-artist）
3. 音频打磨（sound-designer）
4. 手感/juice（gameplay-programmer + technical-artist）

你来设定优先级；团队会在每一步都获得你的批准后执行。

### 第 6.7 步：本地化和无障碍

```
/localize src/
```

扫描硬编码字符串、会破坏翻译的字符串拼接、未考虑文本扩展的文案，以及缺失的 locale 文件。

无障碍会按照阶段 3 的无障碍要求文档中承诺的层级进行审计。

### 阶段 6 阶段门

```
/gate-check polish
```

**通过要求：**

- 至少存在 3 份游戏试玩测试报告
- 已完成协调式打磨（`/team-polish`）
- 没有阻塞性的性能问题
- 满足无障碍层级要求

---

## 阶段 7：发布

### 本阶段会发生什么

你的游戏已经打磨完成、经过测试并准备就绪。现在可以发布了。

### 阶段 7 流水线

```
/release-checklist  -->  /launch-checklist  -->  /team-release
        |                       |                      |
        v                       v                      v
  发布前验证              跨部门完整验证          协调：
  覆盖代码、内容、        （每个部门的          构建、QA 签收、
  商店、法务              Go/No-Go）           部署、上线
                    另外还有：/changelog, /patch-notes, /hotfix
```

### 第 7.1 步：发布清单

```
/release-checklist v1.0.0
```

生成一份全面的发布前清单，覆盖：
- 构建验证（所有平台都能编译并运行）
- 认证要求（平台特定）
- 商店元数据（描述、截图、预告片）
- 法律合规（EULA、隐私政策、分级）
- 存档兼容性
- 分析验证

### 第 7.2 步：上线准备（完整验证）

```
/launch-checklist
```

完整的跨部门验证：

| 部门 | 检查什么 |
|-----------|---------------|
| **工程** | 构建稳定性、崩溃率、内存泄漏、加载时间 |
| **设计** | 功能完整性、教程流程、难度曲线 |
| **美术** | 资源质量、缺失纹理、LOD 级别 |
| **音频** | 缺失声音、混音电平、空间音频 |
| **QA** | 按严重度划分的开放 bug 数量、回归套件通过率 |
| **叙事** | 对白完整性、设定一致性、错别字 |
| **本地化** | 所有字符串已翻译、无截断、locale 测试 |
| **无障碍** | 合规清单、辅助功能测试 |
| **商店** | 元数据完整、截图已批准、定价已设置 |
| **营销** | 新闻包就绪、上线预告片、社媒已排期 |
| **社区** | 补丁说明草稿、FAQ 已准备、支持渠道就绪 |
| **基础设施** | 服务器已扩容、CDN 已配置、监控已开启 |
| **法务** | EULA 已定稿、隐私政策、COPPA/GDPR 合规 |

每一项都会得到 **Go / No-Go** 状态。要发布，全部都必须是 Go。

### 第 7.3 步：生成面向玩家的内容

```
/patch-notes v1.0.0
```

根据 git 历史和冲刺数据生成面向玩家的补丁说明。把开发者语言翻译成玩家语言。

```
/changelog v1.0.0
```

生成内部变更日志（更偏技术，供团队使用）。

### 第 7.4 步：协调发布

```
/team-release
```

通过以下步骤协调 release-manager、QA 和 DevOps：
1. 发布前验证
2. 构建管理
3. 最终 QA 签收
4. 部署准备
5. Go/No-Go 决策

### 第 7.5 步：发版

当你推送到 `main` 或 `develop` 时，`validate-push` hook 会提醒你。
这是有意为之 -- 发布推送应该是慎重的：

```bash
git tag v1.0.0
git push origin main --tags
```

### 第 7.6 步：上线后

**热修复工作流**，用于修复关键生产 bug：

```
/hotfix "当物品数量超过 99 个时玩家丢失存档数据"
```

它会绕过正常的冲刺流程，同时保留完整审计轨迹：
1. 创建 hotfix 分支
2. 实现修复
3. 确保回合并到开发分支
4. 记录事件

**上线稳定后进行事后复盘：**

```
Ask Claude to create a post-mortem using the template at
.claude/docs/templates/post-mortem.md
```

---

## 横切关注点

这些主题适用于所有阶段。

### Director 审查模式

Director 阶段门是专项代理，会在关键工作流步骤审查你的工作。默认情况下，它们会在每个检查点运行。你可以控制获得多少审查。

**在 `/start` 时一次性设置你的审查强度。** 会保存到 `production/review-mode.txt`。

| 模式 | 运行什么 | 适合什么 |
|------|-----------|----------|
| `full` | 每一步都运行所有 director 阶段门 | 新项目、学习系统 |
| `lean` | 只在阶段切换时运行 director（`/gate-check`） | 有经验的开发者 |
| `solo` | 不运行 director 审查 | Game jam、原型、追求速度 |

**单次运行覆盖**，而不改变全局设置：

```
/brainstorm space horror --review full
/architecture-decision --review solo
```

`--review` 标志适用于所有使用阶段门的技能。你可以随时通过直接编辑 `production/review-mode.txt` 或重新运行 `/start` 来更改全局模式。

完整阶段门定义和检查模式：`.claude/docs/director-gates.md`

---

### 协作协议

这个系统是**用户驱动的协作式**，不是自治式。

**模式：** 问题 > 选项 > 决策 > 草案 > 批准

每次代理交互都遵循这个模式：
1. 代理提出澄清问题
2. 代理给出 2-4 个带权衡和理由的选项
3. 你做决定
4. 代理根据你的决定起草
5. 你审阅并优化
6. 代理在写入前询问“我可以把这个写到 [filepath] 吗？”

完整协议和示例请参见 `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`。

### AskUserQuestion 工具

代理会使用 `AskUserQuestion` 工具来结构化展示选项。模式是“先解释，再收集”：先在对话文本里给出完整分析，再用一个干净的 UI 选择器做决定。可用于设计选择、架构决策和战略问题。不要把它用于开放式探索问题或简单的是/否确认。

### 代理协调（3 层层级）

```
第 1 层（Directors）：    creative-director, technical-director, producer
                                          |
第 2 层（Leads）：        game-designer, lead-programmer, art-director,
                           audio-director, narrative-director, qa-lead,
                           release-manager, localization-lead
                                          |
第 3 层（Specialists）：  gameplay-programmer, engine-programmer,
                           ai-programmer, network-programmer, ui-programmer,
                           tools-programmer, systems-designer, level-designer,
                           economy-designer, world-builder, writer,
                           technical-artist, sound-designer, ux-designer,
                           qa-tester, performance-analyst, devops-engineer,
                           analytics-engineer, accessibility-specialist,
                           live-ops-designer, prototyper, security-engineer,
                           community-manager, godot-specialist,
                           godot-gdscript-specialist, godot-shader-specialist,
                           unity-specialist, unity-csharp-specialist,
                           unreal-specialist, unreal-blueprint-specialist,
                           unreal-cpp-specialist
```

**协调规则：**
- 纵向委派：Directors > Leads > Specialists。复杂决策时不要跳级。
- 横向协商：同一层级的代理可以彼此协商，但不能在自己领域之外做出约束性决策。
- 冲突解决：设计冲突交给 `creative-director`。技术冲突交给 `technical-director`。范围冲突交给 `producer`。
- 不允许单方面跨领域改动。

### 自动化 Hooks（安全网）

系统有 12 个会自动运行的 hook：

| Hook | 触发时机 | 它做什么 |
|------|---------|-------------|
| `session-start.sh` | 会话开始 | 显示分支、最近提交、检测 active.md 以便恢复 |
| `detect-gaps.sh` | 会话开始 | 检测新项目（没有引擎、没有概念）并建议 `/start` |
| `pre-compact.sh` | 压缩前 | 将会话状态转储到对话中以便自动恢复 |
| `post-compact.sh` | 压缩后 | 提醒 Claude 从 `active.md` 恢复会话状态 |
| `notify.sh` | 通知事件 | 通过 PowerShell 显示 Windows toast 通知 |
| `validate-commit.sh` | 提交前 | 检查设计文档引用、有效 JSON、无硬编码值 |
| `validate-push.sh` | 推送前 | 在推送到 main/develop 时发出警告 |
| `validate-assets.sh` | 提交前 | 检查资源命名和大小 |
| `validate-skill-change.sh` | 写入 skill 文件时 | 建议在 `.claude/skills/` 变更后运行 `/skill-test` |
| `log-agent.sh` | 代理启动时 | 记录代理调用以供审计 |
| `log-agent-stop.sh` | 代理停止时 | 完成代理审计轨迹（开始 + 停止） |
| `session-stop.sh` | 会话结束 | 最终会话日志记录 |

### 上下文韧性

**会话状态文件：** `production/session-state/active.md` 是一个持续更新的检查点。每完成一个重要里程碑就更新它。任何中断（压缩、崩溃、`/clear`）之后，先读这个文件。

**增量写入：** 在创建多章节文档时，在每章获得批准后立即写入文件。这意味着已完成章节可以在崩溃和上下文压缩中幸存下来。关于已写章节的先前讨论可以安全压缩掉。

**自动恢复：** `session-start.sh` hook 会自动检测并预览 `active.md`。`pre-compact.sh` hook 会在压缩前把状态转储到对话里。

**冲刺状态追踪：** `production/sprint-status.yaml` 是机器可读的故事项追踪器。由 `/sprint-plan`（初始化）和 `/story-done`（状态更新）写入。由 `/sprint-status`、`/help` 和 `/story-done`（下一个故事项）读取。它消除了脆弱的 markdown 扫描。

### 棕地项目迁移

对于已经有部分产物的现有项目：

```
/adopt
```

或者定向执行：

```
/adopt gdds
/adopt adrs
/adopt stories
/adopt infra
```

这会审计现有产物的**格式**（而不是是否存在），将缺口分类为 BLOCKING/HIGH/MEDIUM/LOW，构建有序迁移计划，并写入 `docs/adoption-plan-[date].md`。核心原则：MIGRATION 不是 REPLACEMENT -- 它绝不会重新生成现有工作，只填补空缺。

单个技能也支持回填模式：

```
/design-system retrofit design/gdd/combat-system.md
/architecture-decision retrofit docs/architecture/adr-005.md
```

它们会检测哪些章节已存在、哪些缺失，并且只补缺口。

### 阶段门系统

阶段门是正式检查点。用转阶段名称运行 `/gate-check`：

```
/gate-check concept              # 概念 -> 系统设计
/gate-check systems-design       # 系统设计 -> 技术准备
/gate-check technical-setup      # 技术准备 -> 前期制作
/gate-check pre-production       # 前期制作 -> 制作
/gate-check production           # 制作 -> 打磨
/gate-check polish               # 打磨 -> 发布
```

**判定：**
- **PASS** -- 所有要求都满足，进入下一阶段
- **CONCERNS** -- 要求满足，但存在已知风险，可以通过
- **FAIL** -- 要求未满足，阻止推进，并给出具体修复建议

当阶段门通过时，`production/stage.txt` 会被更新（仅在那时），它控制状态行和 `/help` 行为。

### 逆向文档化

对于存在代码但没有设计文档的情况（棕地项目迁移中常见）：

```
/reverse-document src/gameplay/combat/
```

它会读取现有代码，并从中生成 GDD 格式的设计文档。

---

## 附录 A：代理快速参考

### “我需要做 X -- 应该用哪个代理？”

| 我需要... | 代理 | 层级 |
|-------------|-------|------|
| 想出一个游戏点子 | `/brainstorm` skill | -- |
| 设计一个游戏机制 | `game-designer` | 2 |
| 设计具体公式/数值 | `systems-designer` | 3 |
| 设计一个游戏关卡 | `level-designer` | 3 |
| 设计掉落表 / 经济系统 | `economy-designer` | 3 |
| 构建世界背景设定 | `world-builder` | 3 |
| 编写对白 | `writer` | 3 |
| 规划故事 | `narrative-director` | 2 |
| 规划一个冲刺 | `producer` | 1 |
| 做出创意决策 | `creative-director` | 1 |
| 做出技术决策 | `technical-director` | 1 |
| 实现 gameplay 代码 | `gameplay-programmer` | 3 |
| 实现核心引擎系统 | `engine-programmer` | 3 |
| 实现 AI 行为 | `ai-programmer` | 3 |
| 实现多人游戏 | `network-programmer` | 3 |
| 实现 UI | `ui-programmer` | 3 |
| 构建开发工具 | `tools-programmer` | 3 |
| 审查代码架构 | `lead-programmer` | 2 |
| 创建着色器 / VFX | `technical-artist` | 3 |
| 定义视觉风格 | `art-director` | 2 |
| 定义音频风格 | `audio-director` | 2 |
| 设计音效 | `sound-designer` | 3 |
| 设计 UX 流程 | `ux-designer` | 3 |
| 编写测试用例 | `qa-tester` | 3 |
| 规划测试策略 | `qa-lead` | 2 |
| 剖析性能 | `performance-analyst` | 3 |
| 搭建 CI/CD | `devops-engineer` | 3 |
| 设计分析埋点 | `analytics-engineer` | 3 |
| 检查无障碍 | `accessibility-specialist` | 3 |
| 规划 live operations | `live-ops-designer` | 3 |
| 管理发布 | `release-manager` | 2 |
| 管理本地化 | `localization-lead` | 2 |
| 快速做原型 | `prototyper` | 3 |
| 审计安全 | `security-engineer` | 3 |
| 与玩家沟通 | `community-manager` | 3 |
| Godot 专项帮助 | `godot-specialist` | 3 |
| GDScript 专项帮助 | `godot-gdscript-specialist` | 3 |
| Godot 着色器帮助 | `godot-shader-specialist` | 3 |
| GDExtension 模块 | `godot-gdextension-specialist` | 3 |
| Unity 专项帮助 | `unity-specialist` | 3 |
| Unity DOTS/ECS | `unity-dots-specialist` | 3 |
| Unity 着色器/VFX | `unity-shader-specialist` | 3 |
| Unity Addressables | `unity-addressables-specialist` | 3 |
| Unity UI Toolkit | `unity-ui-specialist` | 3 |
| Unreal 专项帮助 | `unreal-specialist` | 3 |
| Unreal GAS | `ue-gas-specialist` | 3 |
| Unreal 蓝图 | `ue-blueprint-specialist` | 3 |
| Unreal 复制 | `ue-replication-specialist` | 3 |
| Unreal UMG/CommonUI | `ue-umg-specialist` | 3 |

### 代理层级

```
                    creative-director / technical-director / producer
                                         |
          ---------------------------------------------------------------
          |            |           |           |          |        |       |
    game-designer  lead-prog  art-dir  audio-dir  narr-dir  qa-lead  release-mgr
          |            |           |           |          |        |        |
     specialists  programmers  tech-art  snd-design  writer   qa-tester  devops
     (systems,    (gameplay,             (sound)     (world-  (perf,     (analytics,
      economy,     engine,                           builder)  access.)   security)
      level)       ai, net,
                   ui, tools)
```

**升级规则：** 如果两个代理意见不一致，就往上升级。设计冲突交给 `creative-director`。技术冲突交给 `technical-director`。范围冲突交给 `producer`。

---

## 附录 B：Slash 命令快速参考

### 按类别划分的全部 66 条命令

#### 上手与导航（5）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/start` | 引导式上手，路由到正确的工作流 | 任意（首次会话） |
| `/help` | 上下文感知的“我下一步做什么？” | 任意 |
| `/project-stage-detect` | 完整项目审计，用于确定当前阶段 | 任意 |
| `/setup-engine` | 配置引擎、锁定版本、设置偏好 | 1 |
| `/adopt` | 棕地项目审计和迁移计划 | 任意（现有项目） |

#### 游戏设计（6）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/brainstorm` | 带 MDA 分析的协作式创意发散 | 1 |
| `/map-systems` | 将概念拆解为系统索引 | 1-2 |
| `/design-system` | 逐段引导式编写 GDD | 2 |
| `/quick-design` | 面向小改动的轻量规范 | 2+ |
| `/review-all-gdds` | 跨 GDD 一致性和设计理论审查 | 2 |
| `/propagate-design-change` | 查找受 GDD 变更影响的 ADR/故事项 | 5 |

#### UX 与界面（2）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/ux-design` | 编写 UX 规范（screen/flow、HUD、patterns） | 4 |
| `/ux-review` | 验证 UX 规范的无障碍和 GDD 对齐情况 | 4 |

#### 架构（4）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/create-architecture` | 总体架构文档 | 3 |
| `/architecture-decision` | 创建或回填 ADR | 3 |
| `/architecture-review` | 验证所有 ADR 和依赖顺序 | 3 |
| `/create-control-manifest` | 基于已接受 ADR 生成扁平程序员规则 | 3 |

#### 故事项与冲刺（8）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/create-epics` | 将 GDD + ADR 转成史诗项（每个模块一个） | 4 |
| `/create-stories` | 把单个史诗项拆成故事项文件 | 4 |
| `/dev-story` | 实现一个故事项 -- 路由到正确的程序员代理 | 5 |
| `/sprint-plan` | 创建或管理冲刺计划 | 4-5 |
| `/sprint-status` | 快速 30 行冲刺快照 | 5 |
| `/story-readiness` | 验证故事项是否可实施 | 4-5 |
| `/story-done` | 8 阶段故事项完成审查 | 5 |
| `/estimate` | 带风险评估的工作量估算 | 4-5 |

#### 审查与分析（10）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/design-review` | 基于 8 章节标准验证 GDD | 1-2 |
| `/code-review` | 架构代码审查 | 5+ |
| `/balance-check` | 游戏平衡公式分析 | 5-6 |
| `/asset-audit` | 资源命名、格式、大小验证 | 6 |
| `/content-audit` | 比较 GDD 规定内容与已实现内容 | 5 |
| `/scope-check` | 范围膨胀检测 | 5 |
| `/perf-profile` | 性能剖析工作流 | 6 |
| `/tech-debt` | 技术债扫描和优先级排序 | 6 |
| `/gate-check` | 带 PASS/CONCERNS/FAIL 的正式阶段门 | 所有转阶段 |
| `/reverse-document` | 从现有代码生成设计文档 | 任意 |

#### QA 与测试（9）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/qa-plan` | 为某个冲刺或功能生成 QA 测试计划 | 5 |
| `/smoke-check` | QA 交接前的关键路径冒烟测试阶段门 | 5-6 |
| `/soak-test` | 延长游戏会话的持续测试协议 | 6 |
| `/regression-suite` | 映射测试覆盖，找出缺少回归测试的已修 bug | 5-6 |
| `/test-setup` | 搭建测试框架和 CI/CD 流水线 | 4 |
| `/test-helpers` | 生成引擎特定测试辅助库 | 4-5 |
| `/test-evidence-review` | 测试文件和人工证据的质量审查 | 5 |
| `/test-flakiness` | 从 CI 日志中检测非确定性测试 | 5-6 |
| `/skill-test` | 验证 skill 文件的结构和行为正确性 | 任意 |

#### 制作管理（6）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/milestone-review` | 里程碑进度和 go/no-go | 5 |
| `/retrospective` | 冲刺回顾分析 | 5 |
| `/bug-report` | 结构化 bug 报告创建 | 5+ |
| `/bug-triage` | 重新评估开放 bug 的优先级、严重度和负责人 | 5+ |
| `/playtest-report` | 结构化游戏试玩测试会话报告 | 4-6 |
| `/onboard` | 新团队成员入职 | 任意 |

#### 发布（5）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/release-checklist` | 发布前验证 | 7 |
| `/launch-checklist` | 全部门上线准备 | 7 |
| `/changelog` | 自动生成内部变更日志 | 7 |
| `/patch-notes` | 面向玩家的补丁说明 | 7 |
| `/hotfix` | 紧急修复工作流 | 7+ |

#### 创意（2）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/prototype` | 在隔离 worktree 中创建一次性原型 | 4 |
| `/localize` | 字符串提取和验证 | 6-7 |

#### 团队编排（9）

| 命令 | 作用 | 阶段 |
|---------|---------|-------|
| `/team-combat` | 战斗功能：从设计到实现 | 5 |
| `/team-narrative` | 叙事内容：从结构到对白 | 5 |
| `/team-ui` | UI 功能：从 UX 规范到打磨后的实现 | 5 |
| `/team-level` | 关卡：从布局到布置好的遭遇 | 5 |
| `/team-audio` | 音频：从指导到已实现事件 | 5-6 |
| `/team-polish` | 协调式打磨：性能 + 美术 + 音频 + QA | 6 |
| `/team-release` | 发布协调：构建 + QA + 部署 | 7 |
| `/team-live-ops` | Live-ops 规划：赛季活动、战斗通行证、留存 | 7+ |
| `/team-qa` | 完整 QA 周期：策略、执行、覆盖、签收 | 6-7 |

---

## 附录 C：常见工作流

### 工作流 1：“我刚开始，还没有游戏点子”

```
1. /start（根据你当前状态路由）
2. /brainstorm（协作式创意发散，选一个概念）
3. /setup-engine（锁定引擎和版本）
4. /design-review 审查概念文档（可选，推荐）
5. /map-systems（把概念拆成带依赖和优先级的系统）
6. /gate-check concept（确认你已准备好进入系统设计）
7. /design-system 按系统逐个进行（引导式 GDD 编写）
```

### 工作流 2：“我已经有设计了，想开始写代码”

```
1. 对每个 GDD 运行 /design-review（确保它们足够扎实）
2. /review-all-gdds（跨 GDD 一致性）
3. /gate-check systems-design
4. /create-architecture + /architecture-decision（对每个重大决策）
5. /architecture-review
6. /create-control-manifest
7. /gate-check technical-setup
8. /create-epics layer: foundation + /create-stories [slug]（定义史诗项，拆成故事项）
9. /sprint-plan new
10. /story-readiness -> implement -> /story-done（故事项生命周期）
```

### 工作流 3：“我需要在制作中途加入一个复杂功能”

```
1. /design-system 或 /quick-design（取决于范围）
2. /design-review 做验证
3. 如果是在修改现有 GDD，则运行 /propagate-design-change
4. /estimate 评估工作量和风险
5. /team-combat、/team-narrative、/team-ui 等（使用合适的 team 技能）
6. 完成后运行 /story-done
7. 如果影响游戏平衡，则运行 /balance-check
```

### 工作流 4：“生产环境出问题了”

```
1. /hotfix "问题描述"
2. 在 hotfix 分支上实现修复
3. 对修复做 /code-review
4. 运行测试
5. 为 hotfix 构建运行 /release-checklist
6. 部署并回合并
```

### 工作流 5：“我有一个现有项目，想用这套系统”

```
1. /start（选择路径 D -- 现有工作）
2. /project-stage-detect（确定当前阶段）
3. /adopt（审计现有产物，制定迁移计划）
4. /design-system retrofit [path]（补齐 GDD 缺口）
5. /architecture-decision retrofit [path]（补齐 ADR 缺口）
6. 在合适的转阶段点运行 /gate-check
```

### 工作流 6：“开始一个新的冲刺”

```
1. /retrospective（回顾上一个冲刺）
2. /sprint-plan new（创建下一次冲刺）
3. /scope-check（确保范围可控）
4. 每个故事项领取前先运行 /story-readiness
5. 实现故事项
6. 每个已完成故事项运行 /story-done
7. 使用 /sprint-status 快速检查进度
```

### 工作流 7：“发售游戏”

```
1. /gate-check polish（确认打磨阶段已完成）
2. /tech-debt（决定发售时哪些技术债可接受）
3. /localize（最后一次本地化）
4. /release-checklist v1.0.0
5. /launch-checklist（完整跨部门验证）
6. /team-release（协调发布）
7. /patch-notes 和 /changelog
8. 发布！
9. 如果上线后出问题，运行 /hotfix
10. 上线稳定后做事后复盘
```

### 工作流 8：“我迷路了 / 不知道下一步做什么”

```
1. /help（读取你的阶段，检查产物，告诉你下一步）
2. 如果 /help 还不够：/project-stage-detect（完整审计）
3. 如果阶段看起来不对：在你认为所处的转阶段点运行 /gate-check
```

---

## 如何从这套系统中获得最大收益

1. **始终先设计，再实现。** 这套代理系统建立在“写代码之前必须先有设计文档”的假设之上。代理会持续引用 GDD。

2. **跨横切功能时使用 team 技能。** 不要自己手动协调 4 个代理 -- 让 `/team-combat`、`/team-narrative` 等来处理编排。

3. **相信规则系统。** 当规则在代码中标出问题时，就修复它。规则编码了来之不易的游戏开发经验（数据驱动值、delta time、无障碍等）。

4. **主动压缩上下文。** 当上下文使用率达到约 65-70% 时，进行压缩或运行 `/clear`。预压缩 hook 会保存你的进度。不要等到快满了才处理。

5. **使用正确层级的代理。** 不要让 `creative-director` 去写着色器。不要让 `qa-tester` 做设计决策。层级结构是有原因的。

6. **不确定时运行 `/help`。** 它会读取你的真实项目状态，并告诉你最重要的下一步。

7. **把设计交给程序员前先运行 `/design-review`。** 这能尽早发现不完整规范，减少返工。

8. **每个重大功能后都运行 `/code-review`。** 在架构问题扩散之前把它们抓出来。

9. **先给高风险机制做原型。** 一天的原型工作，可能帮你省下一周做一个根本不好用的机制。

10. **让你的冲刺计划诚实。** 定期使用 `/scope-check`。范围膨胀是独立游戏最大的杀手。

11. **用 ADR 记录决策。** 未来的你会感谢现在的你把“为什么这样构建”记录下来。

12. **严格遵守故事项生命周期。** 领取前先 `/story-readiness`，完成后运行 `/story-done`。这样能尽早发现偏差，并保持流水线诚实。

13. **尽早且经常写入文件。** 增量章节写入意味着你的设计决策能在崩溃和压缩中幸存下来。文件才是记忆，不是对话。