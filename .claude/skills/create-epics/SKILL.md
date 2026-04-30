---
name: create-epics
description: "将已批准的 GDD 和架构转换为史诗 — 每个架构模块对应一个史诗。定义范围、管理 ADR、引擎风险和未追溯需求。不会拆分为故事 — 每个史诗创建后运行 /create-stories [epic-slug]。"
argument-hint: "[system-name | layer: foundation|core|feature|presentation | all] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Task, AskUserQuestion
agent: technical-director
---

# Create Epics

史诗是一个命名的、有界的工作体，映射到一个架构模块。
它定义**需要构建什么**以及**架构上由谁负责**。它
不规定实现步骤 — 那是故事的工作。

**在开发接近某个层级时，每个层级运行一次此技能。**
在核心层接近完成之前，不要创建功能层史诗 — 设计
会发生变化。

**输出：** `production/epics/[epic-slug]/EPIC.md` + `production/epics/index.md`

**每个史诗后的下一步：** `/create-stories [epic-slug]`

**何时运行：** 在 `/create-control-manifest` 和 `/architecture-review` 通过后。

---

## 1. 解析参数

解析审查模式（一次性解析，存储用于本次运行的所有门控生成）：
1. 如果传递了 `--review [full|lean|solo]` → 使用该值
2. 否则读取 `production/review-mode.txt` → 使用该值
3. 否则 → 默认为 `lean`

完整检查模式请参见 `.Codex/docs/director-gates.md`。

**模式：**
- `/create-epics all` — 按层级顺序处理所有系统
- `/create-epics layer: foundation` — 仅基础层
- `/create-epics layer: core` — 仅核心层
- `/create-epics layer: feature` — 仅功能层
- `/create-epics layer: presentation` — 仅表现层
- `/create-epics [system-name]` — 一个特定系统
- 无参数 — 询问："您想为哪个层级或系统创建史诗？"

---

## 2. 加载输入

### 步骤 2a — 摘要扫描（快速）

在完整读取任何内容之前，Grep 所有 GDD 的 `## Summary` 部分：

```
Grep pattern="## Summary" glob="design/gdd/*.md" output_mode="content" -A 5
```

对于 `layer:` 或 `[system-name]` 模式：根据摘要快速参考仅过滤范围内的 GDD。跳过完整读取任何超出范围的内容。

### 步骤 2b — 完整文档加载（仅范围内系统）

使用步骤 2a 的 grep 结果，识别哪些系统在范围内。**仅读取范围内系统的完整文档** — 不要读取超出范围的系统或层级的 GDD 或 ADR。

读取范围内系统的：

- `design/gdd/systems-index.md` — 权威系统列表、层级、优先级
- 仅范围内的 GDD（已批准或已设计状态，由步骤 2a 结果过滤）
- `docs/architecture/architecture.md` — 模块所有权和 API 边界
- **仅涵盖范围内系统域的**已接受 ADR — 读取"GDD Requirements Addressed"、"Decision"和"Engine Compatibility"部分；跳过不相关域的 ADR
- `docs/architecture/control-manifest.md` — 从头部获取清单版本日期
- `docs/architecture/tr-registry.yaml` — 用于追溯需求到 ADR 覆盖
- `docs/engine-reference/[engine]/VERSION.md` — 引擎名称、版本、风险级别

报告："已加载 [N] 个 GDD，[M] 个 ADR，引擎：[名称 + 版本]。"

---

## 3. 处理顺序

按依赖安全的层级顺序处理：
1. **Foundation**（无依赖）
2. **Core**（依赖 Foundation）
3. **Feature**（依赖 Core）
4. **Presentation**（依赖 Feature + Core）

在每个层级内，使用 `systems-index.md` 中的顺序。

---

## 4. 定义每个史诗

对于每个系统，将其映射到 `architecture.md` 中的架构模块。

根据 TR 注册表检查 ADR 覆盖：
- **已追溯需求**：有已接受 ADR 覆盖的 TR-ID
- **未追溯需求**：没有 ADR 的 TR-ID — 在继续前警告

在写入任何内容之前向用户展示：

```
## Epic: [系统名称]

**Layer**: [Foundation / Core / Feature / Presentation]
**GDD**: design/gdd/[filename].md
**Architecture Module**: [architecture.md 中的模块名称]
**Governing ADRs**: [ADR-NNNN, ADR-MMMM]
**Engine Risk**: [LOW / MEDIUM / HIGH — 管理 ADR 中的最高风险]
**GDD Requirements Covered by ADRs**: [N / 总数]
**Untraced Requirements**: [列出没有 ADR 的 TR-ID，或"None"]
```

如果存在未追溯需求：
> "⚠️ [系统] 中有 [N] 个需求没有 ADR。可以创建史诗，但
> 这些需求的故事将被标记为阻塞，直到 ADR 存在。
> 先运行 `/architecture-decision`，或使用占位符继续。"

询问："我应该创建史诗：[名称] 吗？"
选项："是，创建它"、"跳过"、"暂停 — 我需要先编写 ADR"

---

## 4b. 制作人史诗结构门控

**审查模式检查** — 在生成 PR-EPIC 前应用：
- `solo` → 跳过。注意："PR-EPIC 已跳过 — Solo 模式。"继续步骤 5（写入史诗文件）。
- `lean` → 跳过（不是 PHASE-GATE）。注意："PR-EPIC 已跳过 — Lean 模式。"继续步骤 5（写入史诗文件）。
- `full` → 正常生成。

在当前层级的所有史诗定义完成后（所有范围内系统的步骤 4 完成），且在写入任何文件之前，通过 Task 使用门控 **PR-EPIC**（`.Codex/docs/director-gates.md`）生成 `producer`。

传递：完整的史诗结构摘要（所有史诗、它们的范围摘要、管理 ADR 数量）、正在处理的层级、里程碑时间线和团队容量。

展示制作人的评估。如果是 UNREALISTIC，在写入前提供修订史诗边界（拆分过大范围或合并过小范围的史诗）。如果是 CONCERNS，提出它们并让用户决定。在制作人门控解决之前不要写入史诗文件。

---

## 5. 写入史诗文件

批准后，询问："我可以将史诗文件写入 `production/epics/[epic-slug]/EPIC.md` 吗？"

用户确认后，写入：

### `production/epics/[epic-slug]/EPIC.md`

```markdown
# Epic: [系统名称]

> **Layer**: [Foundation / Core / Feature / Presentation]
> **GDD**: design/gdd/[filename].md
> **Architecture Module**: [模块名称]
> **Status**: Ready
> **Stories**: 尚未创建 — 运行 `/create-stories [epic-slug]`

## Overview

[1 段描述此史诗实现什么，源自 GDD 概述
和架构模块声明的职责]

## Governing ADRs

| ADR | Decision Summary | Engine Risk |
|-----|-----------------|-------------|
| ADR-NNNN: [标题] | [单行摘要] | LOW/MEDIUM/HIGH |

## GDD Requirements

| TR-ID | Requirement | ADR Coverage |
|-------|-------------|--------------|
| TR-[system]-001 | [注册表中的需求文本] | ADR-NNNN ✅ |
| TR-[system]-002 | [需求文本] | ❌ No ADR |

## Definition of Done

此史诗在以下情况下完成：
- 所有故事通过 `/story-done` 实现、审查并关闭
- `design/gdd/[filename].md` 中的所有验收标准已验证
- 所有逻辑和集成故事在 `tests/` 中有通过的测试文件
- 所有视觉/感觉和 UI 故事在 `production/qa/evidence/` 中有带签署的证据文档

## Next Step

运行 `/create-stories [epic-slug]` 将此史诗拆分为可实现的故事。
```

### 更新 `production/epics/index.md`

创建或更新主索引：

```markdown
# Epics Index

Last Updated: [日期]
Engine: [名称 + 版本]

| Epic | Layer | System | GDD | Stories | Status |
|------|-------|--------|-----|---------|--------|
| [名称] | Foundation | [系统] | [文件] | 尚未创建 | Ready |
```

---

## 6. 门控检查提醒

为请求范围写入所有史诗后：

- **Foundation + Core 完成**：这些是预制作 →
  制作门控所需的。运行 `/gate-check production` 检查就绪状态。
- **提醒**：史诗定义范围。故事定义实现步骤。在开发人员可以开始工作之前，
  为每个史诗运行 `/create-stories [epic-slug]`。

---

## Collaborative Protocol

1. **一次一个史诗** — 在请求创建之前展示每个史诗定义
2. **警告差距** — 在继续前标记未追溯需求
3. **写入前询问** — 在写入任何文件前获得每个史诗的批准
4. **不要创造** — 所有内容来自 GDD、ADR 和架构文档
5. **永远不要创建故事** — 此技能在史诗级别停止

处理完所有请求的史诗后：

- **Verdict: COMPLETE** — 已写入 [N] 个史诗。为每个史诗运行 `/create-stories [epic-slug]`。
- **Verdict: BLOCKED** — 用户拒绝了所有史诗，或未找到符合条件的系统。
