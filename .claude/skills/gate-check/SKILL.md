---
name: gate-check
description: "验证是否已准备好在开发阶段之间推进。生成带有具体阻塞项和所需工件的 PASS/CONCERNS/FAIL 裁决。用户说 '我们是否已准备好转到 X'、'我们能否推进到生产'、'检查我们是否可以开始下一阶段'、'通过门禁' 时使用。"
argument-hint: "[target-phase: systems-design | technical-setup | pre-production | production | polish | release] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, Write
context: fork
model: opus
---

# 阶段门禁验证

此技能验证项目是否已准备好进入下一开发阶段。它会检查所需工件、质量标准和阻塞项。

**区别于** `/project-stage-detect`：那个技能是诊断性的（“我们现在在哪儿？”）。此技能是规范性的（“我们是否已准备好推进？”并给出正式裁决）。

## 开发阶段（7）

项目按以下阶段推进：

1. **概念**：头脑风暴、游戏概念文档
2. **系统设计**：系统映射、编写 GDD
3. **技术准备**：引擎配置、架构决策
4. **前期制作**：原型制作、垂直切片验证
5. **制作阶段**：功能开发（Epic/Feature/Task 跟踪已启用）
6. **打磨**：性能、游玩测试、漏洞修复
7. **发布**：上线准备、认证

**当门禁通过时**，将新的阶段名称写入 `production/stage.txt`
（单行，例如 `Production`）。这会立即更新状态行。

---

## 1. 解析参数

**目标阶段：** `$ARGUMENTS[0]`（留空 = 自动检测当前阶段，然后验证下一阶段转换）

如果存在，也提取 `--review [full|lean|solo]`。注意：在 `solo` 模式下，会跳过总监子代理（CD-PHASE-GATE、TD-PHASE-GATE、PR-PHASE-GATE）；gate-check 仅执行工件存在性检查。在 `lean` 模式下，三个总监仍会运行（阶段门禁本就是 lean 模式的目的）。

- **带参数**：`/gate-check production` — 验证该特定阶段的准备情况
- **无参数**：使用与 `/project-stage-detect` 相同的启发式方法自动检测当前阶段，然后验证下一阶段转换

---

## 2. 阶段门禁定义

### 门禁：概念 → 系统设计

**必需工件：**
- [ ] `design/gdd/game-concept.md` 存在且有内容
- [ ] 已定义游戏支柱（在概念文档中或 `design/gdd/game-pillars.md` 中）

**质量检查：**
- [ ] 游戏概念已审阅（`/design-review` 的裁决不是 MAJOR REVISION NEEDED）
- [ ] 已描述并理解核心循环
- [ ] 已确定目标受众

---

### 门禁：系统设计 → 技术准备

**必需工件：**
- [ ] 系统索引存在于 `design/gdd/systems-index.md`，并至少列出了 MVP 系统
- [ ] `design/gdd/` 中所有 MVP 层级 GDD 都已存在，并且分别通过 `/design-review`
- [ ] `design/gdd/` 中存在跨 GDD 评审报告（来自 `/review-all-gdds`）

**质量检查：**
- [ ] 所有 MVP GDD 都通过单独设计评审（8 个必需部分，没有 MAJOR REVISION NEEDED 裁决）
- [ ] `/review-all-gdds` 的裁决不是 FAIL（跨 GDD 一致性和设计理论检查通过）
- [ ] `/review-all-gdds` 标记的所有跨 GDD 一致性问题都已解决或明确接受
- [ ] 系统依赖关系已在系统索引中映射，并且双向一致
- [ ] MVP 优先级层级已定义
- [ ] 未标记过时的 GDD 引用（较旧的 GDD 已更新，以反映后续 GDD 中做出的决策）

---

### 门禁：技术准备 → 前期制作

**必需工件：**
- [ ] 已选定引擎（CLAUDE.md Technology Stack 不是 `[CHOOSE]`）
- [ ] 技术偏好已配置（`.claude/docs/technical-preferences.md` 已填充）
- [ ] `docs/architecture/` 中至少有 3 份 ADR，覆盖基础层系统（场景管理、事件架构、保存/加载）
- [ ] 引擎参考文档存在于 `docs/engine-reference/[engine]/`
- [ ] 测试框架已初始化：`tests/unit/` 和 `tests/integration/` 目录存在
- [ ] CI/CD 测试工作流存在于 `.github/workflows/tests.yml`（或等价位置）
- [ ] 至少存在一个示例测试文件，以确认框架可用
- [ ] 主架构文档存在于 `docs/architecture/architecture.md`
- [ ] 架构可追溯性索引存在于 `docs/architecture/architecture-traceability.md`
- [ ] `/architecture-review` 已运行（`docs/architecture/` 中存在评审报告文件）
- [ ] `design/accessibility-requirements.md` 存在，并且已提交可访问性层级
- [ ] `design/ux/interaction-patterns.md` 存在（模式库已初始化，即使只有最少内容）

**质量检查：**
- [ ] 架构决策覆盖核心系统（渲染、输入、状态管理）
- [ ] 技术偏好已设置命名约定和性能预算
- [ ] 已定义并记录可访问性层级（即使是 "Basic" 也可以；未定义则不行）
- [ ] 至少已开始一个屏幕的 UX 规范（通常在技术准备期间会设计主菜单或核心 HUD）
- [ ] 所有 ADR 都有一个 **引擎兼容性** 部分，并标注引擎版本
- [ ] 所有 ADR 都有一个 **GDD 要求已覆盖** 部分，并明确链接到 GDD
- [ ] 没有 ADR 引用了 `docs/engine-reference/[engine]/deprecated-apis.md` 中列出的 API
- [ ] 所有 HIGH RISK 引擎域（按 VERSION.md）都已在架构文档中明确处理，或者被标记为开放问题
- [ ] 架构可追溯性矩阵中 **基础层没有任何缺口**
      （所有基础需求在进入前期制作之前都必须有 ADR 覆盖）

**引擎验证**（先读取 `docs/engine-reference/[engine]/VERSION.md`）：
- [ ] 对于触及引擎版本截止点之后 API 的 ADR，都标记了 Knowledge Risk: HIGH/MEDIUM
- [ ] `/architecture-review` 的引擎审计显示没有使用已弃用的 API
- [ ] 所有 ADR 都一致使用同一个引擎版本（没有过时的版本引用）

---

### 门禁：前期制作 → 制作阶段

**必需工件：**
- [ ] `prototypes/` 中至少有 1 个原型，并附带 README
- [ ] `production/sprints/` 中存在第一份冲刺计划
- [ ] 系统索引中的所有 MVP 层级 GDD 都已完成
- [ ] 主架构文档存在于 `docs/architecture/architecture.md`
- [ ] `docs/architecture/` 中至少存在 3 份覆盖基础层决策的 ADR
- [ ] `docs/architecture/control-manifest.md` 存在
      （由 `/create-control-manifest` 基于已接受的 ADR 生成）
- [ ] `production/epics/` 中已定义 Epic，且至少存在 Foundation 和 Core
      层 Epic（使用 `/create-epics layer: foundation` 和
      `/create-epics layer: core` 创建它们，然后对每个 Epic 运行
      `/create-stories [epic-slug]`）
- [ ] 垂直切片构建已存在且可玩（不只是定义了范围）
- [ ] 垂直切片已至少经过 3 次会话的游玩测试（内部也可以）
- [ ] 垂直切片游玩测试报告存在于 `production/playtests/` 或等价位置
- [ ] 关键屏幕的 UX 规范已存在：主菜单、核心游戏 HUD（在 `design/ux/`）、暂停菜单
- [ ] 如果游戏有游戏内 HUD，则 `design/ux/hud.md` 中存在 HUD 设计文档
- [ ] 所有关键屏幕的 UX 规范都已通过 `/ux-review`（裁决为 APPROVED 或 NEEDS REVISION 即可接受）

**质量检查：**
- [ ] **核心循环好玩性已验证**：游玩测试数据证实核心机制是有趣的，而不只是能运行。请明确检查垂直切片游玩测试报告。
- [ ] UX 规范覆盖 MVP 层级 GDD 中所有 UI Requirements 部分
- [ ] 交互模式库记录了关键屏幕中使用的模式
- [ ] `design/accessibility-requirements.md` 中的可访问性层级已在所有关键屏幕 UX 规范中得到体现
- [ ] 冲刺计划引用了 `production/epics/` 中真实的故事文件路径
      （不仅仅是 GDD，故事必须嵌入 GDD req ID + ADR 引用）
- [ ] **垂直切片已完成**，不只是范围已定义，构建演示了完整的核心循环端到端。至少有一个完整的 [开始 → 挑战 → 解决] 循环可运行。
- [ ] 架构文档在基础层或核心层没有未解决的开放问题
- [ ] 所有 ADR 都已用引擎版本标注引擎兼容性部分
- [ ] 所有 ADR 都包含 ADR Dependencies 部分（即使所有字段都是 "None"）
- [ ] 已通过手动验证确认 GDD + 架构 + Epic 彼此一致
      （如果最近没有运行，执行 `/review-all-gdds` 和 `/architecture-review`）
- [ ] **核心幻想已兑现**：至少有一位游玩测试者在未被提示的情况下，独立描述了与核心系统 GDD 的 Player Fantasy 部分相符的体验。

**垂直切片验证**（如果任何项目为 NO，则裁决自动为 FAIL）：
- [ ] 人类已在没有开发者指导的情况下玩通核心循环
- [ ] 游戏在前 2 分钟内能让人明白该做什么
- [ ] 垂直切片构建中不存在严重的“好玩性阻塞”错误
- [ ] 核心机制的交互手感良好（这是主观检查；请询问用户）

> **注意**：如果任何 Vertical Slice 验证项为 NO，则裁决自动为 FAIL
> 无论其他检查结果如何。没有经过验证的 Vertical Slice 就推进，
> 是游戏开发中制作失败的头号原因（根据 GDC 对 155 个项目的事后分析数据）。

---

### 门禁：制作阶段 → 打磨

**必需工件：**
- [ ] `src/` 中有按子系统组织的活动代码
- [ ] GDD 中的所有核心机制都已实现（将 `design/gdd/` 与 `src/` 交叉对照）
- [ ] 主要游戏路径可端到端游玩
- [ ] `tests/unit/` 和 `tests/integration/` 中存在测试文件，覆盖 Logic 和 Integration 故事
- [ ] 本次冲刺中的所有 Logic 故事都有 `tests/unit/` 中对应的单元测试文件
- [ ] 已运行冒烟检查，且裁决为 PASS 或 PASS WITH WARNINGS，报告存在于 `production/qa/`
- [ ] `production/playtests/` 中已记录至少 3 次不同的游玩测试会话
- [ ] 游玩测试报告覆盖：新手体验、中期系统和难度曲线
- [ ] 已明确验证或修订 Game Concept 中的好玩性假设

**质量检查：**
- [ ] 测试通过（通过 Bash 运行测试套件）
- [ ] 任何 bug 跟踪器或已知问题中都没有关键/阻塞级 bug
- [ ] 核心循环按设计运行（与 GDD 验收标准对照）
- [ ] 性能处于预算范围内（检查 technical-preferences.md 中的目标）
- [ ] 游玩测试发现已被审查，且关键好玩性问题已被处理（不只是记录下来）
- [ ] 未发现“困惑循环”——游戏中没有任何一点让超过 50% 的游玩测试者卡住却不知道原因
- [ ] 难度曲线与难度曲线设计文档一致（如果存在 `design/difficulty-curve.md`）
- [ ] 所有已实现屏幕都有对应的 UX 规范（没有“在代码中设计”的屏幕）
- [ ] 交互模式库已更新到实现中使用的所有模式
- [ ] 已根据 `design/accessibility-requirements.md` 中提交的层级验证可访问性合规性

---

### 门禁：打磨 → 发布

**必需工件：**
- [ ] 里程碑计划中的所有功能都已实现
- [ ] 内容完整（设计文档中引用的所有关卡、素材、对白都已存在）
- [ ] 本地化字符串已外置（`src/` 中没有硬编码的面向玩家文本）
- [ ] QA 测试计划存在（`production/qa/` 中有 `/qa-plan` 输出）
- [ ] QA 签署报告存在（`/team-qa` 输出，APPROVED 或 APPROVED WITH CONDITIONS）
- [ ] 所有 Must Have 故事测试证据都已存在（Logic/Integration：测试文件通过；Visual/Feel/UI：`production/qa/evidence/` 中有签署文档）
- [ ] 发布候选构建上的冒烟检查已干净通过（PASS 裁决）
- [ ] 没有来自上一冲刺的测试回归（测试套件完全通过）
- [ ] 平衡数据已审查（已运行 `/balance-check`）
- [ ] 发布清单已完成（已运行 `/release-checklist` 或 `/launch-checklist`）
- [ ] 商店元数据已准备好（如适用）
- [ ] 更新日志 / 补丁说明草稿已完成

**质量检查：**
- [ ] 由 `qa-lead` 签署的完整 QA 通过
- [ ] 所有测试通过
- [ ] 在所有目标平台上都达到性能目标
- [ ] 没有已知的关键、高或中等严重性 bug
- [ ] 可访问性基础功能已覆盖（按键重映射、文本缩放，如适用）
- [ ] 所有目标语言的本地化都已验证
- [ ] 已满足法律要求（EULA、隐私政策、年龄分级，如适用）
- [ ] 构建可顺利编译并打包

---

## 3. 运行门禁检查

**在运行工件检查之前**，先读取 `docs/consistency-failures.md`（如果存在）。
提取其中 Domain 与目标阶段匹配的条目（例如，如果检查
系统设计 → 技术准备，则提取 Economy、Combat 或任何 GDD 域中的条目；如果检查
技术准备 → 前期制作，则提取 Architecture、Engine 中的条目）。
将这些作为上下文保留，目标域中反复出现的冲突模式值得对这些特定检查提高审查强度。

对于目标门禁中的每一项：

### 工件检查
- 使用 `Glob` 和 `Read` 验证文件存在且有有意义的内容
- 不要只检查是否存在，还要验证文件确实有真实内容（不只是模板标题）
- 对于代码检查，验证目录结构和文件数量

### 质量检查
- 对于测试检查：如果已配置测试运行器，则通过 `Bash` 运行测试套件
- 对于设计评审检查：读取 GDD，并检查 8 个必需部分
- 对于性能检查：读取 technical-preferences.md，并与 `tests/performance/` 中的任何性能分析数据或最近的 `/perf-profile` 输出进行比较
- 对于本地化检查：使用 `Grep` 搜索 `src/` 中的硬编码字符串

### 交叉引用检查
- 将 `design/gdd/` 文档与 `src/` 实现进行对照
- 检查架构文档中引用的每个系统都有对应代码
- 验证冲刺计划引用的是真实工作项

---

## 4. 协作评估

对于无法自动验证的项目，请询问用户：

- "我无法自动验证核心循环是否好玩。它已经做过游玩测试了吗？"
- "未找到游玩测试报告。是否做过非正式测试？"
- "没有可用的性能分析数据。你想运行 `/perf-profile` 吗？"

对于无法验证的项目，切勿假定为 PASS。将它们标记为 MANUAL CHECK NEEDED。

---

## 4b. 总监面板评估

在生成最终裁决之前，使用 `.claude/docs/director-gates.md` 中的并行门禁协议，通过 Task 将三位总监作为并行子代理派生出来。三个 Task 调用必须同时发出，不要等一个完成后再开始下一个。

**并行派生：**

1. **`creative-director`** — 门禁 **CD-PHASE-GATE**（`.claude/docs/director-gates.md`）
2. **`technical-director`** — 门禁 **TD-PHASE-GATE**（`.claude/docs/director-gates.md`）
3. **`producer`** — 门禁 **PR-PHASE-GATE**（`.claude/docs/director-gates.md`）

传给每个子代理：目标阶段名称、已存在工件列表，以及该门禁定义中列出的上下文字段。

收集这三份响应，然后呈现总监面板摘要：

```
## 总监面板评估

创意总监:  [READY / CONCERNS / NOT READY]
  [反馈]

技术总监: [READY / CONCERNS / NOT READY]
  [反馈]

制作人:           [READY / CONCERNS / NOT READY]
  [反馈]
```

**应用到裁决：**
- 任何总监返回 NOT READY → 裁决至少为 FAIL（用户可通过明确确认覆盖）
- 任何总监返回 CONCERNS → 裁决至少为 CONCERNS
- 三者均为 READY → 有资格判定为 PASS（但仍受第 3 节中的工件和质量检查约束）

---

## 5. 输出裁决

```
## 门禁检查：[当前阶段] → [目标阶段]

**日期**: [date]
**检查者**: gate-check skill

### 必需工件: [X/Y 已存在]
- [x] design/gdd/game-concept.md：存在，2.4KB
- [ ] docs/architecture/：MISSING（未找到 ADR）
- [x] production/sprints/：存在，1 份冲刺计划

### 质量检查: [X/Y 通过]
- [x] GDD 有 8/8 个必需部分
- [ ] Tests：FAILED（tests/unit/ 中有 3 个失败）
- [?] 核心循环已游玩测试：MANUAL CHECK NEEDED

### 阻塞项
1. **没有架构决策记录（ADR）**：运行 `/architecture-decision` 创建一个，在进入制作阶段前覆盖核心系统架构。
2. **3 个测试失败**：在 `tests/unit/` 中修复失败测试后再推进。

### 建议
- [解决阻塞项的优先行动]
- [不会阻塞的可选改进]

### 裁决: [PASS / CONCERNS / FAIL]
- **PASS**：所有必需工件都存在，所有质量检查都通过
- **CONCERNS**：存在可以在下一阶段处理的轻微缺口
- **FAIL**：必须先解决关键阻塞项，才能推进
```

---

## 5a. 验证链

**步骤 1：** 生成 5 个用于证伪裁决的挑战问题：

对于 **PASS** 草稿：
- "哪些质量检查是我通过实际读取文件验证的，哪些只是推断通过的？"
- "有没有我在未经用户确认的情况下把 MANUAL CHECK NEEDED 项标成 PASS？"
- "我是否确认了所有列出的工件都有真实内容，而不只是空头标题？"
- "我驳回为轻微的任何阻塞项，会不会实际上阻止该阶段成功？"
- "我最不确定的是哪一项检查，为什么？"

对于 **CONCERNS** 草稿：
- "我列出的任何 CONCERN，会不会因项目当前状态而升级为阻塞项？"
- "这些 CONCERN 能否在下一阶段内解决，还是会随着时间变得更严重？"
- "我是否为了避免更难的裁决，把任何 FAIL 条件淡化成了 CONCERN？"
- "我没检查的工件里，会不会暴露出更多阻塞项？"
- "即使单独看每个 CONCERN 都很轻微，它们合在一起会不会构成阻塞问题？"

对于 **FAIL** 草稿：
- "我是否准确区分了硬阻塞项和强建议？"
- "有没有 PASS 项我过于宽松地判定了？"
- "我是否漏掉了用户应该知道的其他阻塞项？"
- "我能否提供一条最小可行的 PASS 路径，指出必须改变的那 3 件事？"
- "这个 FAIL 条件是可解决的，还是说明存在更深层的设计问题？"

**步骤 2：** 独立回答每个问题。
不要引用草稿裁决文本，重新检查具体文件或询问用户。

**步骤 3：** 如有需要则修订：
- 如果任何答案表明遗漏了阻塞项 → 提升裁决（PASS→CONCERNS 或 CONCERNS→FAIL）
- 如果任何答案表明阻塞项被夸大了 → 只有在引用具体证据时才降级
- 如果答案一致 → 确认裁决不变

**步骤 4：** 在最终报告输出中注明验证：
`验证链：[N] 个问题已检查，裁决 [unchanged | revised from X to Y]`

---

## 6. PASS 时更新阶段

当裁决为 **PASS** 且用户确认要推进时：

1. 将新的阶段名称写入 `production/stage.txt`（单行，无尾随换行）
2. 这会立即为今后的所有会话更新状态行

示例：如果通过的是 "前期制作 → 制作阶段" 门禁：
```bash
echo -n "Production" > production/stage.txt
```

**写入前务必先询问**："门禁已通过。可以将 `production/stage.txt` 更新为 'Production' 吗？"

---

## 7. 后续行动

根据裁决，建议具体下一步：

- **没有游戏概念？** → 使用 `/brainstorm` 创建一个
- **没有系统索引？** → 使用 `/map-systems` 将概念拆解为系统
- **缺少设计文档？** → 使用 `/reverse-document` 或委派给 `game-designer`
- **只需小幅设计变更？** → 对约 4 小时以内的变更使用 `/quick-design`（跳过完整 GDD 流程）
- **没有 UX 规范？** → 使用 `/ux-design [screen name]` 编写规范，或使用 `/team-ui [feature]` 走完整流程
- **UX 规范未审阅？** → 使用 `/ux-review [file]` 或 `/ux-review all` 进行验证
- **没有可访问性要求文档？** → 使用可访问性要求模板创建 `design/accessibility-requirements.md`
- **没有交互模式库？** → 使用 `/ux-design patterns` 初始化它
- **GDD 尚未交叉评审？** → 使用 `/review-all-gdds`（在所有 MVP GDD 都分别获批后运行）
- **存在跨 GDD 一致性问题？** → 修复被标记的 GDD，然后重新运行 `/review-all-gdds`
- **没有测试框架？** → 使用适合你的引擎的 `/test-setup` 搭建框架
- **当前冲刺没有 QA 计划？** → 在实施开始前使用 `/qa-plan sprint` 生成一个
- **缺少 ADR？** → 使用 `/architecture-decision` 为单个决策创建它
- **没有主架构文档？** → 使用 `/create-architecture` 生成完整蓝图
- **ADR 缺少引擎兼容性部分？** → 重新运行 `/architecture-decision`
  或手动向现有 ADR 添加引擎兼容性部分
- **缺少控制清单？** → 使用 `/create-control-manifest`（需要已接受的 ADR）
- **缺少 Epic？** → 先使用 `/create-epics layer: foundation`，再使用 `/create-epics layer: core`（需要控制清单）
- **某个 Epic 缺少故事？** → 使用 `/create-stories [epic-slug]`（在每个 Epic 创建后运行）
- **故事尚未达到可实施状态？** → 使用 `/story-readiness` 在开发者接手前验证故事
- **测试失败？** → 委派给 `lead-programmer` 或 `qa-tester`
- **没有游玩测试数据？** → `/playtest-report`
- **少于 3 次游玩测试会话？** → 在推进前进行更多游玩测试。使用 `/playtest-report` 来整理发现。
- **没有难度曲线文档？** → 在打磨前考虑创建 `design/difficulty-curve.md`
- **没有玩家旅程文档？** → 使用玩家旅程模板创建 `design/player-journey.md`
- **需要快速冲刺检查？** → 使用 `/sprint-status` 获取当前冲刺进度快照
- **性能未知？** → `/perf-profile`
- **尚未本地化？** → `/localize`
- **准备好发布？** → `/launch-checklist`

---

## 协作协议

此技能遵循协作设计原则：

1. **先扫描**：检查所有工件和质量门禁
2. **询问未知项**：对于无法验证的内容，不要假定 PASS
3. **呈现发现**：显示完整检查清单及状态
4. **用户决定**：裁决只是建议，最终由用户作决定
5. **获得批准**："可以将此门禁检查报告写入 `production/gate-checks/` 吗？"

**绝不要** 阻止用户推进，裁决只是建议。记录风险，让用户决定是否在存在 CONCERNS 的情况下继续。