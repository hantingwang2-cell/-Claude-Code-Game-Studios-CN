---
name: ux-review
description: "验证 UX 规格、HUD 设计或交互模式库的完整性、无障碍合规性、GDD 对齐度和实现就绪度。输出 APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED 判定结果及具体缺陷。"
argument-hint: "[file-path or 'all' or 'hud' or 'patterns']"
user-invocable: true
allowed-tools: Read, Glob, Grep
agent: ux-designer
---

## 概述 Overview

在 UX 设计文档进入实现流程之前进行验证。
作为 `/team-ui` 流程中 UX 设计与视觉设计/实现之间的质量关卡。

**运行此技能的时机：**
- 使用 `/ux-design` 完成 UX 规格后
- 移交给 `ui-programmer` 或 `art-director` 之前
- 预制作到制作阶段的关卡检查之前（该检查要求关键屏幕具有已审查的 UX 规格）
- 对 UX 规格进行重大修订后

**判定级别：**
- **APPROVED** — 规格完整、一致且可实现
- **NEEDS REVISION** — 发现具体缺陷；移交前需修复但无需完全重新设计
- **MAJOR REVISION NEEDED** — 范围、玩家需求或完整性存在根本性问题；需要大量返工

---

## Phase 1: 解析参数 Parse Arguments

- **具体文件路径**（例如 `/ux-review design/ux/inventory.md`）：验证该文档
- **`all`**：查找 `design/ux/` 中的所有文件并逐一验证
- **`hud`**：专门验证 `design/ux/hud.md`
- **`patterns`**：专门验证 `design/ux/interaction-patterns.md`
- **无参数**：询问用户要验证哪个规格

对于 `all`，首先输出汇总表（文件 | 判定 | 主要问题），然后输出每个文件的完整详情。

---

## Phase 2: 加载交叉引用上下文 Load Cross-Reference Context

在验证任何规格之前，加载：

1. **输入与平台配置**：读取 `.Codex/docs/technical-preferences.md` 并提取 `## Input & Platform`。这是游戏支持哪些输入方法的权威来源 — 使用它来驱动 Phase 3A 中的输入方法覆盖检查，而不是规格自己的头部。如果未配置，则回退到规格头部。
2. `design/accessibility-requirements.md` 中承诺的无障碍层级（如果存在）
3. `design/ux/interaction-patterns.md` 中的交互模式库（如果存在）
4. 规格头部引用的 GDD（读取其 UI Requirements 部分）
5. `design/player-journey.md` 中的玩家旅程图（如果存在），用于上下文到达验证

---

## Phase 3A: UX 规格验证清单 UX Spec Validation Checklist

对基于 `ux-spec.md` 的文档运行所有检查。

### 完整性 Completeness（必需部分）

- [ ] 文档头部包含 Status、Author、Platform Target
- [ ] Purpose & Player Need — 包含玩家视角的需求陈述（而非开发者视角）
- [ ] Player Context on Arrival — 描述玩家的状态和先前活动
- [ ] Navigation Position — 显示屏幕在层级结构中的位置
- [ ] Entry & Exit Points — 记录所有进入来源和退出目的地
- [ ] Layout Specification — 定义区域，包含组件清单表
- [ ] States & Variants — 至少记录：加载、空/已填充和错误状态
- [ ] Interaction Map — 覆盖所有目标输入方法（检查头部的平台目标）
- [ ] Data Requirements — 每个显示的数据元素都有来源系统和所有者
- [ ] Events Fired — 每个玩家操作都有对应的事件或空值说明
- [ ] Transitions & Animations — 至少指定进入/退出过渡
- [ ] Accessibility Requirements — 包含屏幕级别的要求
- [ ] Localization Considerations — 文本元素的最大字符数
- [ ] Acceptance Criteria — 至少 5 个具体可测试的标准

### 质量检查 Quality Checks

**玩家需求清晰度 Player Need Clarity**
- [ ] Purpose 从玩家视角编写，而非系统/开发者视角
- [ ] 玩家到达时的目标明确（"玩家到达时想要 ___"）
- [ ] 玩家到达时的上下文具体（不只是"他们打开了库存"）

**状态完整性 Completeness of States**
- [ ] 记录了错误状态（不只是正常路径）
- [ ] 记录了空状态（无数据场景）
- [ ] 如果屏幕获取异步数据，记录了加载状态
- [ ] 任何带有计时器或自动关闭的状态都记录了持续时间

**输入方法覆盖 Input Method Coverage**
- [ ] 如果平台包括 PC：完全指定了纯键盘导航
- [ ] 如果平台包括主机/手柄：记录了方向键导航和面部按钮映射
- [ ] 在手柄上没有交互需要类似鼠标的精度
- [ ] 定义了焦点顺序（键盘的 Tab 顺序，手柄的方向键顺序）

**数据架构 Data Architecture**
- [ ] 没有数据元素将"UI"列为所有者（UI 不得拥有游戏状态）
- [ ] 为所有实时数据指定了更新频率（不只是"实时" — 什么触发更新？）
- [ ] 为所有数据元素指定了空值处理（数据不可用时显示什么？）

**无障碍 Accessibility**
- [ ] 匹配或超过 `accessibility-requirements.md` 中的无障碍层级
- [ ] 如果是 Basic 层级：没有仅用颜色的信息指示器
- [ ] 如果是 Standard 层级+：记录了焦点顺序，指定了文本对比度
- [ ] 如果是 Comprehensive 层级+：关键状态变化的屏幕阅读器公告
- [ ] 色盲检查：任何颜色编码的元素都有非颜色替代方案

**GDD 对齐 GDD Alignment**
- [ ] 头部引用的每个 GDD UI Requirement 都在此规格中得到处理
- [ ] 没有 UI 元素在没有相应 GDD 要求的情况下显示或修改游戏状态
- [ ] 此规格中没有遗漏任何 GDD UI Requirement（交叉检查引用的 GDD 部分）

**模式库一致性 Pattern Library Consistency**
- [ ] 所有交互组件都引用模式库（或注明它们是新模式）
- [ ] 如果模式库中已存在某个模式行为，则不会从头重新指定
- [ ] 此规格中发明的任何新模式都标记为添加到模式库

**本地化 Localization**
- [ ] 所有文本密集元素都有字符限制警告
- [ ] 任何布局关键文本都标记为需要容纳 40% 的扩展

**验收标准质量 Acceptance Criteria Quality**
- [ ] 标准对于未看过设计文档的 QA 测试人员足够具体
- [ ] 包含性能标准（屏幕在 Xms 内打开）
- [ ] 包含分辨率标准
- [ ] 没有标准需要阅读其他文档才能评估

---

## Phase 3B: HUD 验证清单 HUD Validation Checklist

对基于 `hud-design.md` 的文档运行所有检查。

### 完整性 Completeness

- [ ] 定义了 HUD Philosophy
- [ ] Information Architecture 表涵盖 GDD 中所有具有 UI Requirements 的系统
- [ ] 为所有目标平台定义了带有安全区边距的 Layout Zones
- [ ] 每个 HUD 元素都有完整规格（区域、可见性触发器、数据源、优先级）
- [ ] HUD States by Gameplay Context 至少涵盖：探索、战斗、对话/过场动画、暂停
- [ ] 定义了 Visual Budget（最大同时元素数、最大屏幕占比）
- [ ] Platform Adaptation 涵盖所有目标平台
- [ ] 为玩家可调整元素提供了 Tuning Knobs

### 质量检查 Quality Checks

- [ ] 没有 HUD 元素覆盖中心游戏区域而没有隐藏它的可见性规则
- [ ] 任何 GDD 中存在的信息项要么在 HUD 中，要么明确归类为"隐藏/按需"
- [ ] 所有颜色编码的 HUD 元素都有色盲变体
- [ ] Feedback & Notification 部分的 HUD 元素定义了队列/优先级行为
- [ ] Visual Budget 合规性：总同时元素数在预算内

### GDD 对齐 GDD Alignment

- [ ] `design/gdd/systems-index.md` 中所有具有 UI 类别的系统在 HUD 中都有表示（或有合理的缺失理由）

---

## Phase 3C: 模式库验证清单 Pattern Library Validation Checklist

- [ ] 模式目录索引是最新的（与文档中的实际模式匹配）
- [ ] 指定了所有标准控件模式：按钮变体、切换、滑块、下拉菜单、列表、网格、模态框、对话框、提示、工具提示、进度条、输入字段、标签栏、滚动
- [ ] 当前 UX 规格所需的所有游戏特定模式都存在
- [ ] 每个模式都有：When to Use、When NOT to Use、完整状态规格、无障碍规格、实现说明
- [ ] 包含 Animation Standards 表
- [ ] 包含 Sound Standards 表
- [ ] 模式之间没有冲突的行为（例如，所有导航模式中的"返回"行为一致）

---

## Phase 4: 输出判定 Output the Verdict

```markdown
## UX Review: [Document Name]
**Date**: [date]
**Reviewer**: ux-review skill
**Document**: [file path]
**Platform Target**: [from header]
**Accessibility Tier**: [from header or accessibility-requirements.md]

### Completeness: [X/Y sections present]
- [x] Purpose & Player Need
- [ ] States & Variants — MISSING: error state not documented

### Quality Issues: [N found]
1. **[Issue title]** [BLOCKING / ADVISORY]
   - What's wrong: [specific description]
   - Where: [section name]
   - Fix: [specific action to take]

### GDD Alignment: [ALIGNED / GAPS FOUND]
- GDD [name] UI Requirements — [X/Y requirements covered]
- Missing: [list any uncovered GDD requirements]

### Accessibility: [COMPLIANT / GAPS / NON-COMPLIANT]
- Target tier: [tier]
- [list specific accessibility findings]

### Pattern Library: [CONSISTENT / INCONSISTENCIES FOUND]
- [findings]

### Verdict: APPROVED / NEEDS REVISION / MAJOR REVISION NEEDED
**Blocking issues**: [N] — must be resolved before implementation
**Advisory issues**: [N] — recommended but not blocking

[For APPROVED]: This spec is ready for handoff to `/team-ui` Phase 2
(Visual Design).

[For NEEDS REVISION]: Address the [N] blocking issues above, then re-run
`/ux-review`.

[For MAJOR REVISION NEEDED]: The spec has fundamental gaps in [areas].
Recommend returning to `/ux-design` to rework [sections].
```

---

## Phase 5: 协作协议 Collaborative Protocol

此技能是只读的 — 它从不编辑或写入文件。仅报告发现。

交付判定后：
- 对于 **APPROVED**：建议运行 `/team-ui` 开始实现协调
- 对于 **NEEDS REVISION**：提供帮助修复具体缺陷（"您想让我帮助起草缺失的错误状态吗？"）— 但不要自动修复；等待用户指示
- 对于 **MAJOR REVISION NEEDED**：建议返回 `/ux-design` 并指出需要返工的具体部分

永远不要阻止用户继续 — 判定是建议性的。记录风险，呈现发现，让用户决定是否在有顾虑的情况下继续。选择在 NEEDS REVISION 规格下继续的用户承担记录的风险。
