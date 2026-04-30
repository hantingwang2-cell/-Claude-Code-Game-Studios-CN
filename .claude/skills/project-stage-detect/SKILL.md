---
name: project-stage-detect
description: "自动分析项目状态，检测阶段，识别缺口，并根据现有产物推荐后续步骤。当用户询问'我们开发到哪里了'、'我们处于什么阶段'、'完整项目审计'时使用。"
argument-hint: "[可选：角色过滤器，如 'programmer' 或 'designer']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, Write
model: haiku
# 只读诊断技能 — 无需委派专家代理
---

# 项目阶段检测 (Project Stage Detection)

此技能扫描你的项目以确定其当前开发阶段、产物完整性以及需要关注的缺口。它在以下情况下特别有用：
- 从现有项目开始
- 加入代码库
- 在里程碑前检查缺失内容
- 了解"我们在哪里？"

---

## 工作流程

### 1. 扫描关键目录

分析项目结构和内容：

**设计文档** (`design/`)：
- 统计 `design/gdd/*.md` 中的 GDD 文件数量
- 检查 game-concept.md、game-pillars.md、systems-index.md 是否存在
- 如果 systems-index.md 存在，统计总系统数 vs. 已设计系统数
- 分析完整性（概述、详细设计、边缘情况等）
- 统计 `design/narrative/` 中的叙事文档数量
- 统计 `design/levels/` 中的关卡设计数量

**源代码** (`src/`)：
- 统计源文件数量（语言无关）
- 识别主要系统（包含 5+ 文件的目录）
- 检查 core/、gameplay/、ai/、networking/、ui/ 目录是否存在
- 估算代码行数（粗略规模）

**生产产物** (`production/`)：
- 检查活跃的冲刺计划
- 查找里程碑定义
- 查找路线图文档

**原型** (`prototypes/`)：
- 统计原型目录数量
- 检查 README（已记录 vs 未记录）
- 评估原型是归档状态还是活跃状态

**架构文档** (`docs/architecture/`)：
- 统计 ADR（架构决策记录）数量
- 检查概述/索引文档是否存在

**测试** (`tests/`)：
- 统计测试文件数量
- 估算测试覆盖率（粗略启发式）

### 2. 分类项目阶段

根据扫描的产物确定阶段。首先检查 `production/stage.txt` —
如果存在，使用其值（来自 `/gate-check` 的显式覆盖）。否则，
使用以下启发式规则自动检测（从最高级向后检查）：

| 阶段 | 指标 |
|-------|-----------|
| **Concept（概念）** | 无游戏概念文档，头脑风暴阶段 |
| **Systems Design（系统设计）** | 游戏概念存在，系统索引缺失或不完整 |
| **Technical Setup（技术搭建）** | 系统索引存在，引擎未配置 |
| **Pre-Production（预制作）** | 引擎已配置，`src/` 中有 <10 个源文件 |
| **Production（制作）** | `src/` 中有 10+ 个源文件，活跃开发中 |
| **Polish（打磨）** | 仅显式设置（由 `/gate-check` Production → Polish 关卡设置） |
| **Release（发布）** | 仅显式设置（由 `/gate-check` Polish → Release 关卡设置） |

### 3. 协作式缺口识别

**不要**只是列出缺失的文件。相反，**提出澄清性问题**：

- "我看到战斗代码（`src/gameplay/combat/`）但没有 `design/gdd/combat-system.md`。这是先做的原型，还是应该反向记录文档？"
- "你有 15 个 ADR 但没有架构概述。我应该创建一个来帮助新贡献者吗？"
- "`production/` 中没有冲刺计划。你是在其他地方跟踪工作（Jira、Trello 等）吗？"
- "我找到了游戏概念但没有系统索引。你已经将概念分解为单个系统了吗，还是应该运行 `/map-systems`？"
- "原型目录中有 3 个项目没有 README。这些是实验性的，还是需要文档？"

### 4. 生成阶段报告

使用模板：`.Codex/docs/templates/project-stage-report.md`

**报告结构**：
```markdown
# Project Stage Analysis

**Date**: [date]
**Stage**: [Concept/Systems Design/Technical Setup/Pre-Production/Production/Polish/Release]
**Stage Confidence**: [PASS — clearly detected / CONCERNS — ambiguous signals / FAIL — critical gaps block progress]

## Completeness Overview
- Design: [X%] ([N] docs, [gaps])
- Code: [X%] ([N] files, [systems])
- Architecture: [X%] ([N] ADRs, [gaps])
- Production: [X%] ([status])
- Tests: [X%] ([coverage estimate])

## Gaps Identified
1. [Gap description + clarifying question]
2. [Gap description + clarifying question]

## Recommended Next Steps
[Priority-ordered list based on stage and role]
```

### 5. 角色过滤的建议（可选）

如果用户提供了角色参数（例如 `/project-stage-detect programmer`）：

**Programmer（程序员）**：
- 关注架构文档、测试覆盖率、缺失的 ADR
- 代码到文档的缺口

**Designer（设计师）**：
- 关注 GDD 完整性、缺失的设计章节
- 原型文档

**Producer（制作人）**：
- 关注冲刺计划、里程碑跟踪、路线图
- 跨团队协调文档

**General（通用）**（无角色）：
- 所有缺口的整体视图
- 跨领域的最高优先级项目

### 6. 写入前请求批准

**协作协议**：
```
我已分析了你的项目。以下是我的发现：

[显示摘要]

识别的缺口：
1. [缺口 1 + 问题]
2. [缺口 2 + 问题]

推荐的后续步骤：
- [优先级 1]
- [优先级 2]
- [优先级 3]

我可以将完整的阶段分析写入 production/project-stage-report.md 吗？
```

在创建文件前等待用户批准。

---

## 使用示例

```bash
# 通用项目分析
/project-stage-detect

# 程序员专注的分析
/project-stage-detect programmer

# 设计师专注的分析
/project-stage-detect designer
```

---

## 后续操作

生成报告后，建议相关的后续步骤：

- **概念存在但没有系统索引？** → `/map-systems` 分解为系统
- **缺少设计文档？** → `/reverse-document design src/[system]`
- **缺少架构文档？** → `/architecture-decision` 或 `/reverse-document architecture`
- **原型需要文档？** → `/reverse-document concept prototypes/[name]`
- **没有冲刺计划？** → `/sprint-plan`
- **接近里程碑？** → `/milestone-review`

---

## 协作协议

此技能遵循协作设计原则：

1. **先提问**：询问缺口，不要假设
2. **呈现选项**："我应该创建 X，还是它在其他地方跟踪？"
3. **用户决定**：等待指示
4. **显示草稿**：展示报告摘要
5. **获得批准**："我可以写入 production/project-stage-report.md 吗？"

**永远不要**静默写入文件。**始终**展示发现并在创建产物前询问。
