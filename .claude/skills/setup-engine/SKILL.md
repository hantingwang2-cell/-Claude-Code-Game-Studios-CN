---
name: setup-engine
description: "配置项目的游戏引擎和版本。将引擎固定写入 CLAUDE.md，检测知识缺口，并在版本超出 LLM 训练数据时通过 WebSearch 填充引擎参考文档。"
argument-hint: "[engine] | [engine version] | refresh | upgrade [old-version] [new-version] | 无参数则进入引导选择"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, WebSearch, WebFetch, Task
---

当此技能被调用时：

## 1. 解析参数

四种模式：

- **完整规格**：`/setup-engine godot 4.6` — 已提供引擎和版本
- **仅引擎**：`/setup-engine unity` — 已提供引擎，将查找版本
- **无参数**：`/setup-engine` — 完全引导模式（引擎推荐 + 版本）
- **刷新**：`/setup-engine refresh` — 更新参考文档（见第 10 节）
- **升级**：`/setup-engine upgrade [old-version] [new-version]` — 迁移到新的引擎版本（见第 11 节）

---

## 2. 引导模式（无参数）

如果未指定引擎，运行交互式引擎选择流程：

### 检查是否已有游戏概念
- 如果存在，读取 `design/gdd/game-concept.md` — 提取题材、范围、平台目标、美术风格、团队规模，以及来自 `/brainstorm` 的任何引擎推荐
- 如果不存在概念，告知用户：
  > "未找到游戏概念。可以先运行 `/brainstorm` 来发现你想要构建什么——它也会推荐一个引擎。或者告诉我你的游戏想法，我可以帮你挑选。"

### 如果用户想在没有概念的情况下直接选择，按以下顺序询问：

**问题 1 — 先前经验**（总是先问这个，通过 `AskUserQuestion`）：
- 提示："你以前是否用过以下任一引擎？"
- 选项：`Godot` / `Unity` / `Unreal Engine 5` / `多个——我来解释` / `都没有`
- 如果他们选择了某个具体引擎 → 推荐该引擎。先前经验优先于其他所有因素。与他们确认并跳过矩阵。
- 如果选择“都没有”或“多个” → 继续下面的问题。

**问题 2-6 — 决策矩阵输入**（仅当没有先前引擎经验时）：

**问题 2 — 目标平台**（总是第二个问，通过 `AskUserQuestion` — 平台会在任何其他因素之前排除或强烈偏向某些引擎）：
- 提示："你打算面向哪些平台？"
- 选项：`PC（Steam / Epic）` / `移动端（iOS / Android）` / `主机` / `网页 / 浏览器` / `多平台`
- 直接影响推荐的平台规则：
  - 移动端 → 强烈偏向 Unity；Unreal 并不适合；Godot 对简单移动项目可行
  - 主机 → Unity 或 Unreal；Godot 的主机导出需要第三方发行方或额外大量工作
  - 网页 → Godot 可干净地导出到网页；Unity WebGL 可用；Unreal 的网页支持较差
  - 仅 PC → 所有引擎都可行；由其他因素决定
  - 多平台 → Unity 在 PC/移动/主机之间最具可移植性

1. **游戏类型是什么？**（2D、3D，还是两者都有？）
2. **主要输入方式？**（键盘/鼠标、手柄、触控，还是混合？）
3. **团队规模和经验？**（单人初学者、单人有经验、小团队？）
4. **有没有强烈的语言偏好？**（GDScript、C#、C++、可视化脚本？）
5. **引擎授权预算？**（仅免费，还是可接受商业许可证？）

### 给出推荐

不要使用一个会直接淘汰引擎的简单评分矩阵。相反，要根据用户画像以及下面这些诚实的权衡来推理，然后给出 1-2 个带完整上下文的推荐。始终以让用户选择作结——不要强行下结论。

**引擎的真实权衡：**

**Godot 4**
- 真实优势：2D（同类最佳）、风格化/独立 3D、快速迭代、永久免费（MIT）、开源、学习曲线最平缓、最适合想要完全掌控的单人开发者
- 真实限制：与 Unity/Unreal 相比，3D 生态较薄弱（更少的教程、资产、以及针对 3D 特有问题的社区答案）；大型开放世界 3D 非常困难，在 Godot 中基本未经充分验证；主机导出需要第三方发行方或额外大量工作；专业岗位市场较小
- 授权现实：真正免费，没有任何收入门槛。MIT 许可证意味着你拥有一切。
- 最佳适配：任何规模的 2D 游戏；风格化/氛围感 3D；封闭式 3D 世界（非开放世界）；学习曲线很重要的首个项目；预算在任何规模下都是硬约束的项目

**Unity**
- 真实优势：中等规模 3D 和移动端的行业标准；庞大的资产商店和教程生态；C# 是专业语言；独立开发者最佳主机认证支持；几乎所有题材都有强大的社区
- 真实限制：2023 年的授权争议损害了信任（曾提出运行时费用，后又撤回——政策变更风险仍然真实存在）；C# 的初始学习曲线比 GDScript 更陡；对于简单项目来说编辑器比 Godot 更重
- 授权现实：年收入低于 20 万美元且安装量低于 20 万次时免费（Unity Personal/Plus）。只有当游戏真正成功时才会变贵——大多数独立游戏都不会触及这个门槛。2023 年的争议值得了解，但目前的实际条款对大多数独立开发者来说是合理的。
- 最佳适配：移动游戏；中等规模 3D；面向主机的游戏；有 C# 背景的开发者；需要大型资产商店的项目；2-5 人团队

**Unreal Engine 5**
- 真实优势：一流的 3D 视觉效果（Lumen、Nanite、Chaos 物理）；AAA 和写实 3D 的行业标准；大型开放世界支持成熟且经过生产验证；Blueprint 可视化脚本降低了 C++ 门槛；适合面向高端 PC 或主机的游戏
- 真实限制：学习曲线最陡；编辑器最重（编译慢、项目体积大）；对于风格化/2D/小规模游戏属于过度；C++ 确实很难；不适合移动端或网页；超过 100 万美元总收入后收取 5% 版税
- 授权现实：5% 版税仅在单个作品总收入超过 100 万美元后才适用。对于首个游戏，或任何未达到 100 万美元的游戏，成本为零。这个门槛高到大多数独立开发者永远不会支付。
- 最佳适配：AAA 级 3D；大型开放世界游戏；写实视觉效果；有 C++ 经验或愿意使用 Blueprint 的开发者；面向高端 PC/主机且视觉保真是核心卖点的游戏

**题材特定指导**（将其纳入推荐）：
- 任意风格的 2D → 强烈偏向 Godot
- 风格化 / 氛围感 / 封闭世界 3D → Godot 可行，Unity 是稳妥替代
- 3D 开放世界（大型、无缝）→ Unity 或 Unreal；Godot 在生产上没有经过验证
- 3D 写实 / AAA 级 → Unreal
- 先移动端 → 强烈偏向 Unity
- 先主机 → Unity 或 Unreal；Godot 主机支持需要额外工作
- 恐怖 / 叙事 / 行走模拟 → 任何引擎；匹配美术风格和团队经验
- 动作 RPG / Soulslike → 3D 情况下用 Unity 或 Unreal；社区支持和资产在这里很重要
- 2D 平台跳跃 → Godot
- 策略 / 俯视角 / RTS → 视 2D 还是 3D 选择 Godot 或 Unity

**推荐格式：**
1. 用用户的具体因素作为行，展示一个对比表
2. 给出主推荐，并附上诚实的理由
3. 指出最佳替代方案，以及什么时候应改选它
4. 明确说明："这只是起点，不是最终裁决——你始终可以迁移引擎，许多开发者也会在不同项目之间切换。"
5. 使用 `AskUserQuestion` 进行确认："这个推荐感觉合适吗，还是你想探索另一个引擎？"
   - 选项：`[Primary engine]（推荐）` / `[Alternative engine]` / `[Third engine]` / `Explore further` / `Type something`

**如果用户选择 "Explore further"：**
使用 `AskUserQuestion` 提供与概念相关的深入主题。始终基于用户的实际概念生成这些选项——不要使用通用选项。至少始终包括：
- 主推荐引擎在该概念下的具体限制（例如："Godot 3D 对 [题材] 到底能走多远？"）
- 替代引擎在该概念下的具体权衡
- 语言选择对该概念技术挑战的影响
- 任何概念特定的技术关注点（例如：自适应音频、开放世界流式加载、多人联机 netcode）

用户可以选择多个主题。先深入回答每个所选主题，再返回到引擎确认问题。

---

## 3. 查找当前版本

一旦引擎确定：

- 如果已提供版本，就使用它
- 如果未提供版本，使用 WebSearch 查找最新稳定版：
  - 搜索：`"[engine] latest stable version [current year]"`
  - 与用户确认："[engine] 的最新稳定版是 [version]。要使用这个吗？"

---

## 4. 更新 CLAUDE.md 技术栈

### 语言选择（仅 Godot）

如果选择了 Godot，在显示建议的 Technology Stack 之前，先问用户使用哪种语言：

> "Godot 支持两种主要语言：
>
>   **A) GDScript** — 类 Python，Godot 原生，迭代最快。最适合初学者、单人开发者，以及来自 Python 或 Lua 的团队。
>   **B) C#** — .NET 8+，对 Unity 开发者更熟悉，IDE 工具支持更强（Rider / Visual Studio），在重逻辑场景下性能略优。
>   **C) 两者都用** — GDScript 用于游戏玩法/UI 脚本，C# 用于性能关键系统。属于高级配置——需要在 Godot 旁边安装 .NET SDK。
>
> 本项目主要会使用哪一种？"

记录该选择。它会决定 CLAUDE.md 模板、命名约定、专门化路由，以及整个项目中为代码文件生成的 agent 类型。

读取 `CLAUDE.md` 并向用户展示建议的 Technology Stack 变更。
询问："我可以把这些引擎设置写入 `CLAUDE.md` 吗？"

在进行任何编辑之前等待确认。

更新 Technology Stack 部分，把 `[CHOOSE]` 占位符替换为实际值：

**对于 Godot** — 使用与上面所选语言相匹配的模板。有关全部三个变体（GDScript、C#、Both），请参见本技能底部的 **附录 A**。

**对于 Unity：**
```markdown
- **引擎**: Unity [version]
- **语言**: C#
- **构建系统**: Unity Build Pipeline
- **资源流水线**: Unity Asset Import Pipeline + Addressables
```

**对于 Unreal：**
```markdown
- **引擎**: Unreal Engine [version]
- **语言**: C++（主），Blueprint（玩法原型）
- **构建系统**: Unreal Build Tool (UBT)
- **资源流水线**: Unreal Content Pipeline
```

---

## 5. 填充技术偏好

在更新 CLAUDE.md 之后，创建或更新 `.claude/docs/technical-preferences.md`，填入引擎适配的默认值。先读取现有模板，然后填入：

### 引擎与语言部分
- 按第 4 步中做出的引擎选择填写

### 命名约定（引擎默认值）

**对于 Godot** — 参见 **附录 A** 中的 GDScript、C# 和 Both 变体。

**对于 Unity（C#）：**
- 类：PascalCase（例如 `PlayerController`）
- 公共字段/属性：PascalCase（例如 `MoveSpeed`）
- 私有字段：_camelCase（例如 `_moveSpeed`）
- 方法：PascalCase（例如 `TakeDamage()`）
- 文件：与类同名的 PascalCase（例如 `PlayerController.cs`）
- 常量：PascalCase 或 UPPER_SNAKE_CASE

**对于 Unreal（C++）：**
- 类：带前缀的 PascalCase（`A` 表示 Actor，`U` 表示 UObject，`F` 表示结构体）
- 变量：PascalCase（例如 `MoveSpeed`）
- 函数：PascalCase（例如 `TakeDamage()`）
- 布尔值：`b` 前缀（例如 `bIsAlive`）
- 文件：与类同名但去掉前缀（例如 `PlayerController.h`）

### 输入与平台部分

使用第 2 节收集到的答案（或从游戏概念中提取的内容）填充 `## Input & Platform`。按如下映射推导值：

| 平台目标 | 手柄支持 | 触控支持 |
|---------|---------|---------|
| 仅 PC | 部分（推荐） | 无 |
| 主机 | 完整 | 无 |
| 移动端 | 无 | 完整 |
| PC + 主机 | 完整 | 无 |
| PC + 移动端 | 部分 | 完整 |
| 网页 | 部分 | 部分 |

对于 **Primary Input**，使用该游戏类型的主导输入方式：
- 动作/RPG/平台跳跃，且面向主机 → 手柄
- 策略/点触式/RTS → 键盘/鼠标
- 移动游戏 → 触控
- 跨平台 → 询问用户

展示推导出的值，并在写入前请用户确认或调整。

示例填充部分：
```markdown
## Input & Platform
- **Target Platforms**: PC, Console
- **Input Methods**: Keyboard/Mouse, Gamepad
- **Primary Input**: Gamepad
- **Gamepad Support**: Full
- **Touch Support**: None
- **Platform Notes**: 所有 UI 都必须支持方向键导航。不允许只依赖悬停交互。
```

### 其余部分
- 性能预算：保留为 `[TO BE CONFIGURED]`，并附带建议：
  > "典型目标：60fps / 16.6ms 帧预算。现在要设置这些吗？"
- 测试：建议使用适合引擎的框架（Godot 用 GUT，Unity 用 NUnit 等）
- 禁止模式 / 允许库：保留占位符

### 引擎专门化路由

还要在 `technical-preferences.md` 中填充 `## Engine Specialists` 部分，并为所选引擎使用正确的路由：

**对于 Godot** — 参见 **附录 A** 中与所选语言匹配的路由表。

**对于 Unity：**
```markdown
## Engine Specialists
- **Primary**: unity-specialist
- **Language/Code Specialist**: unity-specialist（C# 审查 — 主专家已覆盖）
- **Shader Specialist**: unity-shader-specialist（Shader Graph、HLSL、URP/HDRP 材质）
- **UI Specialist**: unity-ui-specialist（UI Toolkit UXML/USS、UGUI Canvas、运行时 UI）
- **Additional Specialists**: unity-dots-specialist（ECS、Jobs 系统、Burst 编译器）、unity-addressables-specialist（资源加载、内存管理、内容目录）
- **Routing Notes**: 进行架构和通用 C# 代码审查时调用主专家。任何 ECS/Jobs/Burst 代码都调用 DOTS 专家。渲染和视觉效果调用 shader 专家。所有界面实现调用 UI 专家。资源管理系统调用 Addressables 专家。

### 文件扩展名路由

| 文件扩展名 / 类型 | 要生成的 Specialist |
|-----------------------|---------------------|
| 游戏代码（.cs 文件） | unity-specialist |
| Shader / 材质文件（.shader、.shadergraph、.mat） | unity-shader-specialist |
| UI / 屏幕文件（.uxml、.uss、Canvas 预制体） | unity-ui-specialist |
| 场景 / 预制体 / 关卡文件（.unity、.prefab） | unity-specialist |
| 原生扩展 / 插件文件（.dll、native plugins） | unity-specialist |
| 通用架构审查 | unity-specialist |
```

**对于 Unreal：**
```markdown
## Engine Specialists
- **Primary**: unreal-specialist
- **Language/Code Specialist**: ue-blueprint-specialist（Blueprint 图）或 unreal-specialist（C++）
- **Shader Specialist**: unreal-specialist（无专门的 shader 专家——主专家覆盖材质）
- **UI Specialist**: ue-umg-specialist（UMG widgets、CommonUI、输入路由、widget 样式）
- **Additional Specialists**: ue-gas-specialist（Gameplay Ability System、属性、gameplay effects）、ue-replication-specialist（属性复制、RPC、客户端预测、netcode）
- **Routing Notes**: 进行 C++ 架构和广泛引擎决策时调用主专家。Blueprint 图架构和 BP/C++ 边界设计调用 Blueprint 专家。所有能力和属性代码调用 GAS 专家。任何多人或网络系统调用复制专家。所有 UI 实现调用 UMG 专家。

### 文件扩展名路由

| 文件扩展名 / 类型 | 要生成的 Specialist |
|-----------------------|---------------------|
| 游戏代码（.cpp、.h 文件） | unreal-specialist |
| Shader / 材质文件（.usf、.ush、Material 资源） | unreal-specialist |
| UI / 屏幕文件（.umg、UMG Widget Blueprints） | ue-umg-specialist |
| 场景 / 预制体 / 关卡文件（.umap、.uasset） | unreal-specialist |
| 原生扩展 / 插件文件（Plugin .uplugin、modules） | unreal-specialist |
| Blueprint 图（.uasset BP classes） | ue-blueprint-specialist |
| 通用架构审查 | unreal-specialist |
```

### 协作步骤
向用户展示填好的偏好设置。对于 Godot，要包含所选语言，并说明完整的命名约定和路由表位于本技能的附录 A 中：
> "这里是 [engine]（[language if Godot]）的默认技术偏好。命名约定和专门化路由在本技能的附录 A 中——我会应用 [GDScript/C#/Both] 变体。你想自定义其中任何一项，还是让我保存默认值？"

对于其他所有引擎，直接展示默认值，不要引用附录。

在写入文件之前等待批准。

---

## 6. 确定知识缺口

检查引擎版本是否可能超出 LLM 的训练数据范围。

**已知近似覆盖范围**（随着模型变化更新此项）：
- LLM 知识截止：**2025 年 5 月**
- Godot：训练数据很可能覆盖到 ~4.3
- Unity：训练数据很可能覆盖到 ~2023.x / early 6000.x
- Unreal：训练数据很可能覆盖到 ~5.3 / early 5.4

将用户选择的版本与这些基线比较：

- **在训练数据范围内** → `LOW RISK` — 参考文档可选，但建议生成
- **接近边缘** → `MEDIUM RISK` — 建议生成参考文档
- **超出训练数据** → `HIGH RISK` — 必须生成参考文档

告知用户自己处于哪一类，以及原因。

---

## 7. 填充引擎参考文档

### 如果在训练数据范围内（LOW RISK）：

创建一个最小的 `docs/engine-reference/<engine>/VERSION.md`：

```markdown
# [Engine] — 版本参考

| Field | Value |
|-------|-------|
| **Engine Version** | [version] |
| **Project Pinned** | [today's date] |
| **LLM Knowledge Cutoff** | 2025 年 5 月 |
| **Risk Level** | LOW — 版本在 LLM 训练数据范围内 |

## Note

这个引擎版本在 LLM 的训练数据范围内。引擎参考文档是可选的，但如果 agent 建议了错误的 API，也可以以后再补充。

随时运行 `/setup-engine refresh` 以填充完整的参考文档。
```

不要创建 breaking-changes.md、deprecated-apis.md 等文件——它们会增加上下文成本，但价值很小。

### 如果超出训练数据（MEDIUM 或 HIGH RISK）：

通过搜索网页创建完整的参考文档集合：

1. **搜索官方迁移/升级指南**：
   - `"[engine] [old version] to [new version] migration guide"`
   - `"[engine] [version] breaking changes"`
   - `"[engine] [version] changelog"`
   - `"[engine] [version] deprecated API"`

2. **从官方文档抓取并提取**：
   - 从训练截止点到当前版本之间的逐版本破坏性变更
   - 已弃用 API 及替代方案
   - 新特性和最佳实践

询问："我可以在 `docs/engine-reference/<engine>/` 下创建引擎参考文档吗？"

在写入任何文件前等待确认。

3. **创建完整的参考目录**：
   ```
   docs/engine-reference/<engine>/
   ├── VERSION.md              # 版本固定 + 知识缺口分析
   ├── breaking-changes.md     # 逐版本破坏性变更
   ├── deprecated-apis.md      # “不要用 X → 改用 Y” 表格
   ├── current-best-practices.md  # 自训练截止点以来的新实践
   └── modules/                # 按子系统划分的参考文档（按需创建）
   ```

4. **使用来自网页搜索的真实数据填充每个文件**，并遵循现有参考文档中建立的格式。每个文件都必须带有 "Last verified: [date]" 标题。

5. **对于 module 文件**：仅为发生了显著变更的子系统创建 module。不要创建空的或极简的 module 文件。

---

## 8. 更新 CLAUDE.md 导入

询问："我可以更新 CLAUDE.md 中的 `@` 导入，让它指向新的引擎参考吗？"

等待确认，然后把 "Engine Version Reference" 下的 `@` 导入更新为指向正确的引擎：

```markdown
## Engine Version Reference

@docs/engine-reference/<engine>/VERSION.md
```

如果之前的导入指向的是不同引擎（例如从 Godot 切换到 Unity），则进行更新。

---

## 9. 更新 Agent 指令

在进行任何编辑之前，先询问："我可以在引擎 specialist agent 文件中添加一个 Version Awareness 部分吗？"

针对所选引擎的 specialist agents，确认它们是否有 "Version Awareness" 部分。如果没有，按照现有 Godot specialist agents 中的模式添加一个。

该部分应指导 agent：
1. 读取 `docs/engine-reference/<engine>/VERSION.md`
2. 在建议代码前检查已弃用 API
3. 检查相关版本迁移中的破坏性变更
4. 使用 WebSearch 验证不确定的 API

---

## 10. 刷新子命令

如果以 `/setup-engine refresh` 调用：

1. 读取现有的 `docs/engine-reference/<engine>/VERSION.md`，获取当前引擎和版本
2. 使用 WebSearch 检查：
   - 自上次验证以来的新引擎发布
   - 更新后的迁移指南
   - 新近弃用的 API
3. 使用新发现更新所有参考文档
4. 更新所有被修改文件上的 "Last verified" 日期
5. 报告发生了什么变化

---

## 11. 升级子命令

如果以 `/setup-engine upgrade [old-version] [new-version]` 调用：

### 第 1 步 — 读取当前版本状态

读取 `docs/engine-reference/<engine>/VERSION.md`，确认当前固定版本、风险等级，以及已记录的任何迁移说明 URL。如果未在参数中提供 `old-version`，则使用该文件中的固定版本。

### 第 2 步 — 获取迁移指南

使用 WebSearch 和 WebFetch 找到 `old-version` 与 `new-version` 之间的官方迁移指南：

- 搜索：`"[engine] [old-version] to [new-version] migration guide"`
- 搜索：`"[engine] [new-version] breaking changes changelog"`
- 从 VERSION.md 中抓取已记录的迁移指南 URL，或者使用通过搜索找到的 URL。

提取：重命名的 API、移除的 API、默认值变化、行为变化，以及任何“必须迁移”的项目。

### 第 3 步 — 升级前审计

扫描 `src/` 中使用了目标版本里已知已弃用或已更改 API 的代码：

- 使用 Grep 搜索从迁移指南中提取的已弃用 API 名称（例如旧函数名、已移除节点类型、已更改属性名）
- 列出每个匹配到的文件，以及找到的具体 API 引用

将审计结果以表格形式呈现：

```
Pre-Upgrade Audit: [engine] [old-version] → [new-version]
==========================================================

需要修改的文件：
  File                              | Deprecated API Found       | Effort
  --------------------------------- | -------------------------- | ------ 
  src/gameplay/player_movement.gd   | old_api_name               | Low
  src/ui/hud.gd                     | removed_node_type          | Medium

需要关注的破坏性变更：
  - [来自迁移指南的变更描述]
  - [来自迁移指南的变更描述]

建议的迁移顺序（按依赖排序）：
  1. [依赖最少的系统/层先做]
  2. [下一个系统]
  ...
```

如果在 `src/` 中未找到已弃用 API，报告："No deprecated API usage found in src/ — upgrade may be low-risk."

### 第 4 步 — 更新前确认

在进行任何更改前询问用户：

> "预升级审计已完成。发现 [N] 个文件使用了已弃用 API。
> 是否继续将 VERSION.md 升级到 [new-version]？
> （这将更新固定版本并添加迁移说明——它不会更改任何源文件。源代码迁移通过 story 手动完成或自动完成。）"

在继续前等待明确确认。

### 第 5 步 — 更新 VERSION.md

确认后：

1. 更新 `docs/engine-reference/<engine>/VERSION.md`：
   - `Engine Version` → `[new-version]`
   - `Project Pinned` → 今天的日期
   - `Last Docs Verified` → 今天的日期
   - 如果新版本超出了 LLM 知识截止点，则重新评估并更新 `Risk Level` 和 `Post-Cutoff Version Timeline` 表
   - 添加 `## Migration Notes — [old-version] → [new-version]` 部分，包含：迁移指南 URL、关键破坏性变更、在本项目中发现的已弃用 API，以及审计中建议的迁移顺序

2. 如果引擎参考目录中存在 `breaking-changes.md` 或 `deprecated-apis.md`，则把新版本的变更追加到这些文件中。

### 第 6 步 — 升级后提醒

在更新 VERSION.md 之后，输出：

```
VERSION.md 已更新: [engine] [old-version] → [new-version]

下一步：
1. 迁移上面列出的 [N] 个文件中的已弃用 API 用法
2. 在实际升级引擎二进制文件后运行 /setup-engine refresh，以验证是否遗漏了新的弃用项
3. 运行 /architecture-review — 引擎升级可能使引用特定 API 或引擎能力的 ADR 失效
4. 如果有任何 ADR 失效，运行 /propagate-design-change 以更新下游故事项
```

---

## 12. 输出摘要

设置完成后，输出：

```
引擎设置完成
=====================
引擎:          [name] [version]
语言:          [GDScript | C# | GDScript + C# | C# | C++ + Blueprint]
知识风险:      [LOW/MEDIUM/HIGH]
参考文档:      [created/skipped]
CLAUDE.md:     [updated]
技术偏好:      [created/updated]
Agent 配置:    [verified]

下一步：
1. 查看 docs/engine-reference/<engine>/VERSION.md
2. [如果来自 /brainstorm] 运行 /map-systems，把你的概念拆解成独立系统
3. [如果来自 /brainstorm] 运行 /design-system，按系统逐节撰写 GDD
4. [如果来自 /brainstorm] 运行 /prototype [core-mechanic] 测试核心循环
5. [如果是新起点] 运行 /brainstorm 来发现你的游戏概念
6. 创建你的第一个里程碑：/sprint-plan new
```

---

裁定：**COMPLETE** — 引擎已配置，参考文档已填充。

## 约束

- 永远不要猜测引擎版本——始终通过 WebSearch 或用户确认进行验证
- 永远不要在未询问的情况下覆盖现有参考文档——只能追加或更新
- 如果参考文档已经存在于其他引擎，替换前先询问
- 在修改 CLAUDE.md 之前，始终先向用户展示你准备更改的内容
- 如果 WebSearch 返回模糊结果，向用户展示并让他们决定

---

## 附录 A — Godot 语言配置

所有 Godot 特定的、与语言相关的配置变体。供第 4 和第 5 节引用——仅在 Godot 是所选引擎时相关。使用与第 4 节中所选语言相匹配的小节。

---

### A1. CLAUDE.md Technology Stack 模板

**GDScript：**
```markdown
- **引擎**: Godot [version]
- **语言**: GDScript（主），通过 GDExtension 使用 C++（性能关键）
- **构建系统**: SCons（引擎），Godot Export Templates
- **资源流水线**: Godot Import System + 自定义资源流水线
```

**C#：**
```markdown
- **引擎**: Godot [version]
- **语言**: C#（.NET 8+，主），通过 GDExtension 使用 C++（仅原生插件）
- **构建系统**: .NET SDK + Godot Export Templates
- **资源流水线**: Godot Import System + 自定义资源流水线
```

**Both — GDScript + C#：**
```markdown
- **引擎**: Godot [version]
- **语言**: GDScript（游戏玩法/UI 脚本），C#（性能关键系统），通过 GDExtension 使用 C++（仅原生）
- **构建系统**: .NET SDK + Godot Export Templates
- **资源流水线**: Godot Import System + 自定义资源流水线
```

---

### A2. 命名约定

**GDScript：**
- 类：PascalCase（例如 `PlayerController`）
- 变量/函数：snake_case（例如 `move_speed`）
- 信号：snake_case 的过去式（例如 `health_changed`）
- 文件：与类匹配的 snake_case（例如 `player_controller.gd`）
- 场景：与根节点匹配的 PascalCase（例如 `PlayerController.tscn`）
- 常量：UPPER_SNAKE_CASE（例如 `MAX_HEALTH`）

**C#：**
- 类：PascalCase（`PlayerController`）——也必须是 `partial`
- 公共属性/字段：PascalCase（`MoveSpeed`、`JumpVelocity`）
- 私有字段：`_camelCase`（`_currentHealth`、`_isGrounded`）
- 方法：PascalCase（`TakeDamage()`、`GetCurrentHealth()`）
- 信号委托：PascalCase + `EventHandler` 后缀（`HealthChangedEventHandler`）
- 文件：与类匹配的 PascalCase（`PlayerController.cs`）
- 场景：与根节点匹配的 PascalCase（`PlayerController.tscn`）
- 常量：PascalCase（`MaxHealth`、`DefaultMoveSpeed`）

**Both — GDScript + C#：**
对 `.gd` 文件使用 GDScript 约定，对 `.cs` 文件使用 C# 约定。不存在混合语言文件——边界按文件划分。若不确定新系统应使用哪种语言，询问用户并将决定记录在 `technical-preferences.md` 中。

---

### A3. 引擎专门化路由

**GDScript：**
```markdown
## Engine Specialists
- **Primary**: godot-specialist
- **Language/Code Specialist**: godot-gdscript-specialist（所有 .gd 文件）
- **Shader Specialist**: godot-shader-specialist（.gdshader 文件、VisualShader 资源）
- **UI Specialist**: godot-specialist（没有专门的 UI 专家——主专家覆盖所有 UI）
- **Additional Specialists**: godot-gdextension-specialist（仅 GDExtension / 原生 C++ 绑定）
- **Routing Notes**: 进行架构决策、ADR 验证和跨领域代码审查时调用主专家。进行代码质量、信号架构、静态类型强制和 GDScript 习惯用法时调用 GDScript 专家。进行材质设计和 shader 代码时调用 shader 专家。仅在涉及原生扩展时调用 GDExtension 专家。

### File Extension Routing

| 文件扩展名 / 类型 | 要生成的 Specialist |
|-----------------------|---------------------|
| 游戏代码（.gd 文件） | godot-gdscript-specialist |
| Shader / 材质文件（.gdshader、VisualShader） | godot-shader-specialist |
| UI / 屏幕文件（Control 节点、CanvasLayer） | godot-specialist |
| 场景 / 预制体 / 关卡文件（.tscn、.tres） | godot-specialist |
| 原生扩展 / 插件文件（.gdextension、C++） | godot-gdextension-specialist |
| 通用架构审查 | godot-specialist |
```

**C#：**
```markdown
## Engine Specialists
- **Primary**: godot-specialist
- **Language/Code Specialist**: godot-csharp-specialist（所有 .cs 文件）
- **Shader Specialist**: godot-shader-specialist（.gdshader 文件、VisualShader 资源）
- **UI Specialist**: godot-specialist（没有专门的 UI 专家——主专家覆盖所有 UI）
- **Additional Specialists**: godot-gdextension-specialist（仅 GDExtension / 原生 C++ 绑定）
- **Routing Notes**: 进行架构决策、ADR 验证和跨领域代码审查时调用主专家。进行代码质量、[Signal] 委托模式、[Export] 属性、.csproj 管理以及 Godot 特定 C# 习惯用法时调用 C# 专家。进行材质设计和 shader 代码时调用 shader 专家。仅在涉及原生 C++ 插件时调用 GDExtension 专家。

### File Extension Routing

| 文件扩展名 / 类型 | 要生成的 Specialist |
|-----------------------|---------------------|
| 游戏代码（.cs 文件） | godot-csharp-specialist |
| Shader / 材质文件（.gdshader、VisualShader） | godot-shader-specialist |
| UI / 屏幕文件（Control 节点、CanvasLayer） | godot-specialist |
| 场景 / 预制体 / 关卡文件（.tscn、.tres） | godot-specialist |
| 项目配置（.csproj、NuGet） | godot-csharp-specialist |
| 原生扩展 / 插件文件（.gdextension、C++） | godot-gdextension-specialist |
| 通用架构审查 | godot-specialist |
```

**Both — GDScript + C#：**
```markdown
## Engine Specialists
- **Primary**: godot-specialist
- **GDScript Specialist**: godot-gdscript-specialist（.gd 文件——游戏玩法/UI 脚本）
- **C# Specialist**: godot-csharp-specialist（.cs 文件——性能关键系统）
- **Shader Specialist**: godot-shader-specialist（.gdshader 文件、VisualShader 资源）
- **UI Specialist**: godot-specialist（没有专门的 UI 专家——主专家覆盖所有 UI）
- **Additional Specialists**: godot-gdextension-specialist（仅 GDExtension / 原生 C++ 绑定）
- **Routing Notes**: 进行跨语言架构决策以及判断哪些系统应放在哪种语言中时调用主专家。对 .gd 文件调用 GDScript 专家。对 .cs 文件及 .csproj 管理调用 C# 专家。跨语言边界优先使用信号而不是直接方法调用。

### File Extension Routing

| 文件扩展名 / 类型 | 要生成的 Specialist |
|-----------------------|---------------------|
| 游戏代码（.gd 文件） | godot-gdscript-specialist |
| 游戏代码（.cs 文件） | godot-csharp-specialist |
| 跨语言边界决策 | godot-specialist |
| Shader / 材质文件（.gdshader、VisualShader） | godot-shader-specialist |
| UI / 屏幕文件（Control 节点、CanvasLayer） | godot-specialist |
| 场景 / 预制体 / 关卡文件（.tscn、.tres） | godot-specialist |
| 项目配置（.csproj、NuGet） | godot-csharp-specialist |
| 原生扩展 / 插件文件（.gdextension、C++） | godot-gdextension-specialist |
| 通用架构审查 | godot-specialist |
```