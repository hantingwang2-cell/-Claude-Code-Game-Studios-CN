# 技能流程图

展示技能如何在 7 个开发阶段中串联起来的可视化地图。
这些图示说明了每个技能在执行前后会运行什么，以及它们之间会传递哪些产物。

---

## 完整流水线概览（从零到发布）

```text
PHASE 1: CONCEPT
  /start ──────────────────────────────────────────────────────► 路由到 A/B/C/D
  /brainstorm ──────────────────────────────────────────────────► design/gdd/game-concept.md
  /setup-engine ────────────────────────────────────────────────► CLAUDE.md + technical-preferences.md
  /design-review [game-concept.md] ────────────────────────────► 概念已验证
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 systems-design
        │
        ▼
PHASE 2: SYSTEMS DESIGN
  /map-systems ────────────────────────────────────────────────► design/gdd/systems-index.md
        │
        ▼（按依赖顺序逐个处理每个系统）
  /design-system [name] ──────────────────────────────────────► design/gdd/[system].md
  /design-review [system].md ─────────────────────────────────► 单个 GDD 的评审意见
        │
        ▼（所有 MVP GDD 完成后）
  /review-all-gdds ────────────────────────────────────────────► design/gdd/gdd-cross-review-[date].md
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 technical-setup
        │
        ▼
PHASE 3: TECHNICAL SETUP
  /create-architecture ────────────────────────────────────────► docs/architecture/master.md
  /architecture-decision (×N) ─────────────────────────────────► docs/architecture/[adr-nnn].md
  /architecture-review ────────────────────────────────────────► 评审报告 + docs/architecture/tr-registry.yaml
  /create-control-manifest ────────────────────────────────────► docs/architecture/control-manifest.md
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 pre-production
        │
        ▼
PHASE 4: PRE-PRODUCTION
  [UX — 在 epics 之前完成，这样写 stories 时已有规格可引用]
  /ux-design [screen/hud/patterns] ────────────────────────────► design/ux/*.md
  /ux-review ──────────────────────────────────────────────────► UX 规格已批准（/team-ui 的 HARD gate）

  [测试基础设施 — 在 stories 引用测试之前先搭好脚手架]
  /test-setup ─────────────────────────────────────────────────► 测试框架 + CI/CD pipeline
  /test-helpers ───────────────────────────────────────────────► tests/helpers/[engine-specific].gd

  [Stories + prototype]
  /create-epics [layer] ───────────────────────────────────────► production/epics/*/EPIC.md
  /create-stories [epic-slug] ─────────────────────────────────► production/epics/*/story-*.md
  /prototype [core-mechanic] ──────────────────────────────────► prototypes/[name]/
  /playtest-report ────────────────────────────────────────────► tests/playtest/vertical-slice.md
  /sprint-plan new ────────────────────────────────────────────► production/sprints/sprint-01.md
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 production
        │
        ▼
PHASE 5: PRODUCTION（重复进行的 sprint 循环）
  /sprint-status ──────────────────────────────────────────────► sprint 快照
  /story-readiness [story] ────────────────────────────────────► story 验证为 READY
        │
        ▼（领取并实现）
  /dev-story [story] ──────────────────────────────────────────► 路由到正确的 programmer agent
        │
        ▼（实现过程中按需执行）
  /code-review ────────────────────────────────────────────────► 代码评审报告
  /scope-check ────────────────────────────────────────────────► 检测到 scope creep / 范围清晰
  /content-audit ──────────────────────────────────────────────► 识别出 GDD 内容缺口
  /bug-report ─────────────────────────────────────────────────► production/qa/bugs/bug-NNN.md
  /bug-triage ─────────────────────────────────────────────────► bugs 重新排优先级并分配负责人

  [面向功能领域的团队技能 — 在开发完整功能时启动]
  /team-combat / /team-narrative / /team-ui / /team-level / /team-audio

  [每个 sprint 的 QA 周期]
  /qa-plan ────────────────────────────────────────────────────► production/qa/qa-plan-sprint-NN.md
  /smoke-check ────────────────────────────────────────────────► smoke test gate（PASS/FAIL）
  /regression-suite ───────────────────────────────────────────► 覆盖缺口 + 缺失的回归测试
  /test-evidence-review ───────────────────────────────────────► 证据质量报告
  /test-flakiness ─────────────────────────────────────────────► flaky test 报告
        │
        ▼
  /story-done [story] ─────────────────────────────────────────► story 已关闭 + 暴露下一个 story
  /sprint-plan [next] ─────────────────────────────────────────► 下一个 sprint
        │
        ▼（完成 Production 里程碑后）
  /milestone-review ───────────────────────────────────────────► 里程碑报告
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 polish
        │
        ▼
PHASE 6: POLISH
  /perf-profile ───────────────────────────────────────────────► 性能报告 + 修复项
  /balance-check ──────────────────────────────────────────────► 数值平衡报告 + 修复项
  /asset-audit ────────────────────────────────────────────────► 资产合规性报告
  /tech-debt ──────────────────────────────────────────────────► docs/tech-debt-register.md
  /soak-test ──────────────────────────────────────────────────► soak test 协议 + 结果
  /localize ───────────────────────────────────────────────────► 本地化就绪报告
  /team-polish ────────────────────────────────────────────────► 打磨 sprint 已编排
  /team-qa ────────────────────────────────────────────────────► 完整 QA 周期签核
  /gate-check ─────────────────────────────────────────────────► PASS → 进入 release
        │
        ▼
PHASE 7: RELEASE
  /launch-checklist ───────────────────────────────────────────► 上线就绪报告
  /release-checklist ──────────────────────────────────────────► 平台专项检查清单
  /changelog ──────────────────────────────────────────────────► CHANGELOG.md
  /patch-notes ────────────────────────────────────────────────► 面向玩家的说明
  /team-release ───────────────────────────────────────────────► 发布流水线已编排
        │
        ▼（上线后，持续进行）
  /hotfix ─────────────────────────────────────────────────────► 带审计轨迹的紧急修复
  /team-live-ops ──────────────────────────────────────────────► live-ops 内容计划
```

---

## 技能链：/design-system 详解

展示单个 GDD 如何被撰写、评审，并交接给架构阶段：

```text
systems-index.md（输入）
game-concept.md（输入）
上游 GDD（如有，则为输入）
        │
        ▼
/design-system [name]
        │
        ├── 预检查：可行性表 + 引擎风险标记
        │
        ├── 章节循环 × 8：
        │     question → options → decision → draft → approval → WRITE
        │     [每个章节在批准后立即写入文件]
        │
        └── 输出：design/gdd/[system].md（完整，包含全部 8 个章节）
                │
                ▼
        /design-review design/gdd/[system].md
                │
                ├── APPROVED → 在 systems-index 中标记 DONE，继续下一个系统
                ├── NEEDS REVISION → agent 展示具体问题，重新进入章节循环
                └── MAJOR REVISION → 在进入下一个系统前需要进行较大幅度的重设计
                        │
                        ▼（所有 MVP GDD 完成并经过交叉评审后）
                /review-all-gdds
                        │
                        └── 输出：gdd-cross-review-[date].md
```

---

## 技能链：UX / UI 流水线详解

UX 规格在 Phase 4（Pre-Production）编写，先于 epics，这样
story 的验收标准就可以引用明确的 UX 产物。

```text
design/gdd/*.md（提取出的 UI/UX 需求）
design/player-journey.md（如果已编写，用于描述情感曲线）
        │
        ▼
/ux-design hud              → design/ux/hud.md
/ux-design screen [name]    → design/ux/screens/[name].md
/ux-design patterns         → design/ux/interaction-patterns.md
        │
        ▼
/ux-review design/ux/
        │
        ├── APPROVED → UX 规格就绪，继续执行 /create-epics
        ├── NEEDS REVISION → 列出阻塞问题 → 修复 → 重新评审
        └── MAJOR REVISION → 存在根本性 UX 问题 → 在编写 epics 前重新设计
                │
                ▼（APPROVED 之后——在 Phase 5 实现 UI 功能时）
        /team-ui
                │
                ├── Phase 1: /ux-design（如果仍有缺失规格） + /ux-review
                ├── Phase 2: 视觉设计（art-director）
                ├── Phase 3: 布局实现（ui-programmer）
                ├── Phase 4: 无障碍审计（accessibility-specialist）
                └── Phase 5: 最终评审

Note: /ux-design 和 /ux-review 属于 Phase 4（Pre-Production）。
      /team-ui 属于构建 UI 功能时的 Phase 5（Production）。
```

---

## 技能链：Dev Story 流程详解

展示一个 story 如何从 backlog 流转到关闭：

```text
/story-readiness [story]
        │
        ├── READY → Status: ready-for-dev → 可领取进入实现
        ├── NEEDS WORK → agent 展示具体缺口 → 解决后重新检查 readiness
        └── BLOCKED → ADR 仍为 Proposed，或上游 story 未完成
                │
                ▼（READY 之后）
        /dev-story [story]
                │
                ├── 读取：story 文件、关联的 GDD 需求、ADR 决策、control manifest
                ├── 路由到：gameplay-programmer / engine-programmer / ui-programmer / 等
                │
                └── 开始实现
                        │
                        ▼（可选，在实现过程中或实现后）
                /code-review          → 对改动集进行架构评审
                /scope-check          → 验证是否相对原始 story 标准发生 scope creep
                /test-evidence-review → 验证测试文件与人工证据的质量
                        │
                        ▼
                /story-done [story]
                        │
                        ├── COMPLETE → Status: Complete，sprint-status.yaml 已更新，下一个 story 已暴露
                        ├── COMPLETE WITH NOTES → 已完成，但部分标准延后处理（已记录）
                        └── BLOCKED → 无法验证验收标准 → 调查阻塞原因
```

---

## 技能链：Story 生命周期（从 Backlog 到 Closed）

展示一个 story 如何从 backlog 进入 closed（摘要视图）：

```text
/create-epics [layer]
        │
        └── 输出：production/epics/[slug]/EPIC.md
                │
                ▼
        /create-stories [epic-slug]
                │
                └── 输出：production/epics/[slug]/story-NNN-[slug].md
                            （Status: Ready；若 ADR 为 Proposed，则为 Blocked）
                │
                ▼
        /story-readiness [story]
                │
                ├── READY → /dev-story → 实现 → /story-done
                ├── NEEDS WORK → 解决缺口 → 重新运行
                └── BLOCKED → 先修复上游依赖
```

---

## 技能链：QA 流水线详解

```text
[Phase 4 — 一次性基础设施搭建]
/test-setup ────────────────────────────────────────────────────► 测试框架已搭好 + CI/CD 已接通
/test-helpers ──────────────────────────────────────────────────► tests/helpers/[engine].gd（GDUnit4、NUnit 等）

[Phase 5 — 每个 sprint 的 QA 周期]
/qa-plan [sprint or feature]
        │
        ├── 读取：story 文件、GDD、验收标准
        ├── 按测试类型对每个 story 分类：
        │     Logic → 自动化单元测试（BLOCKING）
        │     Integration → 集成测试或有文档记录的试玩测试（BLOCKING）
        │     Visual/Feel → 截图 + lead 签核（ADVISORY）
        │     UI → 手工 walkthrough 或交互测试（ADVISORY）
        │     Config/Data → smoke check（ADVISORY）
        └── 输出：production/qa/qa-plan-sprint-NN.md
                │
                ▼
        /smoke-check
                │
                ├── PASS → QA 交接通过
                └── FAIL → 阻止 sprint 收尾 → 先修复关键路径
                        │
                        ▼
                /regression-suite
                        │
                        └── 覆盖缺口 + 已修复 bug 中缺少回归测试的列表
                                │
                                ▼
                        /test-evidence-review
                                │
                                └── 验证的是证据质量，而不仅是证据是否存在
                                        │
                                        ▼（如果有 CI 运行历史可用）
                        /test-flakiness
                                │
                                └── flaky test 报告 + 修复建议

[Phase 6 — 扩展稳定性测试]
/soak-test ─────────────────────────────────────────────────────► soak test 协议 + 观察结果
/team-qa ───────────────────────────────────────────────────────► 用于 release gate 的完整 QA 周期签核

[持续进行 — bug 管理]
/bug-report ────────────────────────────────────────────────────► production/qa/bugs/bug-NNN.md
/bug-triage ────────────────────────────────────────────────────► open bugs 重新排优先级并分配负责人

[元层面 — harness 校验]
/skill-test [lint|spec|catalog] ────────────────────────────────► 对 skill 文件进行结构与行为检查
```

---

## 技能链：UX 流水线详解（遗留参考）

```text
design/gdd/*.md（提取出的 UX 需求）
design/player-journey.md（情感曲线）
        │
        ▼
/ux-design hud              → design/ux/hud.md
/ux-design screen [name]    → design/ux/screens/[name].md
/ux-design patterns         → design/ux/interaction-patterns.md
        │
        ▼
/ux-review design/ux/
        │
        ├── APPROVED → 所有规格均已就绪，可交给 /team-ui
        ├── NEEDS REVISION → 列出阻塞问题 → 修复 → 重新评审
        └── MAJOR REVISION → 存在根本性 UX 问题 → 需要进行较大幅度重设计
                │
                ▼（APPROVED 之后）
        /team-ui
                │
                ├── Phase 1: 加载上下文 + /ux-design（若规格缺失）
                ├── Phase 2: 视觉设计（art-director）
                ├── Phase 3: 布局实现（ui-programmer）
                ├── Phase 4: 无障碍审计（accessibility-specialist）
                └── Phase 5: 最终评审
```

---

## Brownfield Onboarding 流程

适用于已有项目基础的情况（使用 `/start` 的选项 D，或直接运行）：

```text
/project-stage-detect    → 阶段识别报告
        │
        ▼
/adopt
        │
        ├── Phase 1: 检测已存在的内容
        ├── Phase 2: FORMAT 审计（不只看是否存在）
        ├── Phase 3: 分类缺口（BLOCKING / HIGH / MEDIUM / LOW）
        ├── Phase 4: 有序迁移计划
        ├── Phase 5: 写入 docs/adoption-plan-[date].md
        └── Phase 6: 就地修复最紧急的缺口（可选）
                │
                ▼
        /design-system retrofit [path]    → 补齐缺失的 GDD 章节
        /architecture-decision retrofit [path] → 补齐缺失的 ADR 章节
        /gate-check                       → 你当前处于流水线的哪个位置？
```

---

## 如何阅读这些图示

| Symbol | Meaning |
|--------|---------|
| `──►` | 产出该工件 |
| `│ ▼` | 流向下一步 |
| `├──` | 分支（多个可能结果） |
| `×N` | 执行 N 次（每个系统、story 等一次） |
| `(input)` | 被技能读取，但不是在这里产出 |
| `[optional]` | 不是 gate 通过的必需项 |
| `WRITE`（大写） | 立即写入磁盘文件 |

---

## 常见入口点

| Where you are | Run this |
|---------------|---------|
| 全新开始，毫无头绪 | `/start` → `/brainstorm` |
| 有概念，但没选引擎 | `/setup-engine` |
| 已有概念和引擎 | `/map-systems` |
| 正在做 systems design | `/design-system [next system]` 或 `/map-systems next` |
| 所有 GDD 都完成了 | `/review-all-gdds` → `/gate-check` |
| 正在做 technical setup | `/create-architecture` → `/architecture-decision` |
| 开始做 UX 设计 | `/ux-design screen [name]` 或 `/ux-design hud` |
| 搭建测试脚手架 | `/test-setup` → `/test-helpers` |
| 已有 stories，准备开始编码 | `/story-readiness [story]` → `/dev-story [story]` |
| story 已完成 | `/story-done [story]` |
| 为某个 sprint 运行 QA | `/qa-plan` → `/smoke-check` → `/regression-suite` |
| bug backlog 需要整理 | `/bug-triage` |
| 进行扩展稳定性测试 | `/soak-test` |
| 不确定该做什么 | `/help` |
| 现有项目 | `/adopt` |
