<p align="center">
  <h1 align="center">Claude Code 游戏工作室</h1>
  <p align="center">
    将单个 Claude Code 会话变成一个完整的游戏开发工作室。
    <br />
    49 个智能体。72 项技能。一个协调一致的 AI 团队。
  </p>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT 许可证"></a>
  <a href=".claude/agents"><img src="https://img.shields.io/badge/agents-49-blueviolet" alt="49 个智能体"></a>
  <a href=".claude/skills"><img src="https://img.shields.io/badge/skills-72-green" alt="72 项技能"></a>
  <a href=".claude/hooks"><img src="https://img.shields.io/badge/hooks-12-orange" alt="12 个钩子"></a>
  <a href=".claude/rules"><img src="https://img.shields.io/badge/rules-11-red" alt="11 条规则"></a>
  <a href="https://docs.anthropic.com/en/docs/claude-code"><img src="https://img.shields.io/badge/built%20for-Claude%20Code-f5f5f5?logo=anthropic" alt="专为 Claude Code 打造"></a>
  <a href="https://www.buymeacoffee.com/donchitos3"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://github.com/sponsors/Donchitos"><img src="https://img.shields.io/badge/GitHub%20Sponsors-Support%20this%20project-ea4aaa?logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
</p>

---

## 这样做的原因

一个人借助 AI 独立做游戏很强大，但单个聊天会话没有结构。没人会阻止你硬编码魔法数字、跳过设计文档，或者写出意大利面式代码。没有 QA 复核，没有设计评审，也没人会问“这真的符合游戏的愿景吗？”

**Claude Code Game Studios** 通过为你的 AI 会话提供真实工作室的结构来解决这个问题。你得到的不是一个通用型助手，而是 49 个专用智能体，按工作室层级组织起来——守护愿景的总监、负责各自领域的部门负责人，以及负责实际执行工作的专家。每个智能体都有明确的职责、上报路径和质量门控。

结果是：你仍然做出每一个决定，但现在你有了一支会提出正确问题、尽早发现错误，并让你的项目从最初的头脑风暴到发布始终保持有序的团队。

---

## 目录

- [包含内容](#包含内容)
- [工作室层级](#工作室层级)
- [斜杠命令](#斜杠命令)
- [快速开始](#快速开始)
- [升级](#升级)
- [项目结构](#项目结构)
- [工作原理](#工作原理)
- [设计理念](#设计理念)
- [自定义](#自定义)
- [平台支持](#平台支持)
- [社区](#社区)
- [支持此项目](#支持此项目)
- [许可证](#许可证)

---

## 包含内容

| 类别 | 数量 | 说明 |
|----------|-------|-------------|
| **智能体** | 49 | 覆盖设计、编程、美术、音频、叙事、QA 和制作的专用子智能体 |
| **技能** | 72 | 覆盖每个工作流阶段的斜杠命令（`/start`、`/design-system`、`/create-epics`、`/create-stories`、`/dev-story`、`/story-done` 等） |
| **钩子** | 12 | 在提交、推送、资源变更、会话生命周期、智能体审计轨迹和缺口检测时自动验证 |
| **规则** | 11 | 在编辑玩法、引擎、AI、UI、网络代码等内容时强制执行按路径限定的编码标准 |
| **模板** | 39 | 用于 GDD、UX 规格、ADR、冲刺计划、HUD 设计、无障碍等内容的文档模板 |

## 工作室层级

智能体按三个层级组织，匹配真实工作室的运作方式：

```
第 1 层级 — 总监（Opus）
  creative-director    technical-director    producer

第 2 层级 — 部门负责人（Sonnet）
  game-designer        lead-programmer       art-director
  audio-director       narrative-director    qa-lead
  release-manager      localization-lead

第 3 层级 — 专家（Sonnet/Haiku）
  gameplay-programmer  engine-programmer     ai-programmer
  network-programmer   tools-programmer      ui-programmer
  systems-designer     level-designer        economy-designer
  technical-artist     sound-designer        writer
  world-builder        ux-designer           prototyper
  performance-analyst  devops-engineer       analytics-engineer
  security-engineer    qa-tester             accessibility-specialist
  live-ops-designer    community-manager
```

### 引擎专家

模板包含适用于三大主流引擎的智能体组。使用与你项目匹配的那一组：

| 引擎 | 主智能体 | 子专家 |
|--------|-----------|-----------------|
| **Godot 4** | `godot-specialist` | GDScript、Shaders、GDExtension |
| **Unity** | `unity-specialist` | DOTS/ECS、Shaders/VFX、Addressables、UI Toolkit |
| **Unreal Engine 5** | `unreal-specialist` | GAS、Blueprints、Replication、UMG/CommonUI |

## 斜杠命令

在 Claude Code 中输入 `/` 即可访问全部 72 项技能：

**入门与导航**
`/start` `/help` `/project-stage-detect` `/setup-engine` `/adopt`

**游戏设计**
`/brainstorm` `/map-systems` `/design-system` `/quick-design` `/review-all-gdds` `/propagate-design-change`

**美术与资产**
`/art-bible` `/asset-spec` `/asset-audit`

**UX 与界面设计**
`/ux-design` `/ux-review`

**架构**
`/create-architecture` `/architecture-decision` `/architecture-review` `/create-control-manifest`

**故事与冲刺**
`/create-epics` `/create-stories` `/dev-story` `/sprint-plan` `/sprint-status` `/story-readiness` `/story-done` `/estimate`

**审查与分析**
`/design-review` `/code-review` `/balance-check` `/content-audit` `/scope-check` `/perf-profile` `/tech-debt` `/gate-check` `/consistency-check`

**QA 与测试**
`/qa-plan` `/smoke-check` `/soak-test` `/regression-suite` `/test-setup` `/test-helpers` `/test-evidence-review` `/test-flakiness` `/skill-test` `/skill-improve`

**制作**
`/milestone-review` `/retrospective` `/bug-report` `/bug-triage` `/reverse-document` `/playtest-report`

**发布**
`/release-checklist` `/launch-checklist` `/changelog` `/patch-notes` `/hotfix`

**创意与内容**
`/prototype` `/onboard` `/localize`

**团队编排**（协调多个智能体共同完成单个功能）
`/team-combat` `/team-narrative` `/team-ui` `/team-release` `/team-polish` `/team-audio` `/team-level` `/team-live-ops` `/team-qa`

## 快速开始

### 前提条件

- [Git](https://git-scm.com/)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`npm install -g @anthropic-ai/claude-code`)
- **推荐**：[jq](https://jqlang.github.io/jq/)（用于钩子验证）和 Python 3（用于 JSON 验证）

如果缺少可选工具，所有钩子都会优雅降级——不会出故障，只是会失去验证。

### 安装

1. **克隆或作为模板使用**：
   ```bash
   git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
   cd my-game
   ```

2. **打开 Claude Code** 并启动一个会话：
   ```bash
   claude
   ```

3. **运行 `/start`** —— 系统会询问你当前处于哪个阶段（毫无头绪、模糊概念、清晰设计、已有工作），并引导你进入正确的工作流。不会擅自假设。

   或者，如果你已经知道自己需要什么，也可以直接跳到某个具体技能：
   - `/brainstorm` — 从零探索游戏创意
   - `/setup-engine godot 4.6` — 如果你已经知道要用哪个，就配置你的引擎
   - `/project-stage-detect` — 分析现有项目

## 升级

已经在使用这个模板的旧版本？查看 [UPGRADING.md](UPGRADING.md) 获取逐步迁移说明、版本间变更概览，以及哪些文件可以安全覆盖、哪些需要手动合并。

## 项目结构

```
CLAUDE.md                           # 主配置
.claude/
  settings.json                     # 钩子、权限、安全规则
  agents/                           # 49 个智能体定义（Markdown + YAML 前置元数据）
  skills/                           # 72 个斜杠命令（每个技能一个子目录）
  hooks/                            # 12 个钩子脚本（bash、跨平台）
  rules/                            # 11 条按路径限定的编码标准
  statusline.sh                     # 状态栏脚本（上下文%、模型、阶段、史诗面包屑）
  docs/
    workflow-catalog.yaml           # 7 阶段流水线定义（由 /help 读取）
    templates/                      # 39 个文档模板
src/                                # 游戏源代码
assets/                             # 美术、音频、VFX、着色器、数据文件
design/                             # GDD、叙事文档、关卡设计
docs/                               # 技术文档和 ADR
tests/                              # 测试套件（单元、集成、性能、试玩测试）
tools/                              # 构建与流水线工具
prototypes/                         # 一次性原型（与 `src/` 隔离）
production/                         # 冲刺计划、里程碑、发布跟踪
```

## 工作原理

### 智能体协调

智能体遵循结构化的委派模型：

1. **纵向委派** — 总监向负责人委派，负责人再向专家委派
2. **横向协商** — 同层级智能体可以彼此协商，但不能做出跨领域的约束性决定
3. **冲突解决** — 分歧会升级到共同上级（设计归 `creative-director`，技术归 `technical-director`）
4. **变更传播** — 跨部门变更由 `producer` 协调
5. **领域边界** — 智能体不会在没有明确委派的情况下修改其领域之外的文件

### 协作式，而非自主式

这不是一个自动驾驶系统。每个智能体都遵循严格的协作协议：

1. **提问** — 智能体会在提出方案前先提问
2. **呈现选项** — 智能体会给出 2-4 个选项，并列出优缺点
3. **由你决定** — 最终决定权始终在你手里
4. **草拟** — 智能体会在定稿前展示工作内容
5. **批准** — 没有你的确认，任何内容都不会写入

你始终掌控全局。智能体提供结构和专业知识，而不是自主性。

### 自动化安全

**钩子**会在每个会话中自动运行：

| 钩子 | 触发条件 | 作用 |
|------|---------|------|
| `validate-commit.sh` | PreToolUse (Bash) | 检查硬编码值、TODO 格式、JSON 有效性和设计文档章节；如果命令不是 `git commit`，会提前退出 |
| `validate-push.sh` | PreToolUse (Bash) | 推送到受保护分支时发出警告；如果命令不是 `git push`，会提前退出 |
| `validate-assets.sh` | PostToolUse (Write/Edit) | 验证命名约定和 JSON 结构；如果文件不在 `assets/` 中，会提前退出 |
| `session-start.sh` | 会话开启 | 显示当前分支和最近提交，用于快速定位上下文 |
| `detect-gaps.sh` | 会话开启 | 检测新项目（建议 `/start`），并在已有代码或原型时发现缺失的设计文档 |
| `pre-compact.sh` | 压缩前 | 保留会话进度笔记 |
| `post-compact.sh` | 压缩后 | 提醒 Claude 从 `active.md` 恢复会话状态 |
| `notify.sh` | 通知事件 | 通过 PowerShell 显示 Windows Toast 通知 |
| `session-stop.sh` | 会话关闭 | 将 `active.md` 归档到会话日志，并记录 git 活动 |
| `log-agent.sh` | 智能体被创建 | 审计轨迹开始——记录子智能体调用 |
| `log-agent-stop.sh` | 智能体停止 | 审计轨迹结束——完成子智能体记录 |
| `validate-skill-change.sh` | PostToolUse (Write/Edit) | 在任何 `.claude/skills/` 变更后建议运行 `/skill-test` |

> **注意**：`validate-commit.sh`、`validate-assets.sh` 和 `validate-skill-change.sh` 会在每次 Bash/Write 工具调用时触发；当命令或文件路径不相关时，它们会立即退出（exit 0）。这是正常的钩子行为，不是性能问题。

`settings.json` 中的**权限规则**会自动允许安全操作（`git status`、测试运行），并阻止危险操作（强制推送、`rm -rf`、读取 `.env` 文件）。

### 按路径限定的规则

编码标准会根据文件位置自动强制执行：

| 路径 | 强制执行 |
|------|----------|
| `src/gameplay/**` | 数据驱动的数值、使用 `delta time`、禁止引用 UI |
| `src/core/**` | 热路径零分配、线程安全、API 稳定性 |
| `src/ai/**` | 性能预算、可调试性、数据驱动参数 |
| `src/networking/**` | 服务器权威、版本化消息、安全性 |
| `src/ui/**` | 不拥有游戏状态、可直接本地化、无障碍 |
| `design/gdd/**` | 必需的 8 个章节、公式格式、边界情况 |
| `tests/**` | 测试命名、覆盖率要求、夹具模式 |
| `prototypes/**` | 放宽标准、必须有 README、需记录假设 |

## 设计理念

此模板建立在专业游戏开发实践之上：

- **MDA 框架** — 用于游戏设计的机制、动态、美学分析
- **自我决定理论** — 用于玩家动机的自主性、胜任感、关系性
- **心流状态设计** — 用挑战-技能平衡提升玩家投入度
- **Bartle 玩家类型** — 受众定位与验证
- **验证驱动开发** — 先测试，再实现

## 自定义

这是一个**模板**，不是一个锁死的框架。一切都应当可自定义：

- **添加/移除智能体** — 删除不需要的智能体文件，或为你的领域添加新智能体
- **编辑智能体提示词** — 调整智能体行为，加入项目特定知识
- **修改技能** — 调整工作流以匹配你团队的流程
- **添加规则** — 为项目目录结构创建新的按路径限定规则
- **调优钩子** — 调整验证严格度，添加新的检查
- **选择引擎** — 使用 Godot、Unity 或 Unreal 智能体组（也可以都不用）
- **设置审查强度** — `full`（所有总监门控）、`lean`（仅阶段门控）或 `solo`（无门控）。可在 `/start` 期间设置，也可编辑 `production/review-mode.txt`。任意技能运行时都可以用 `--review solo` 覆盖。

## 平台支持

已在带 Git Bash 的 **Windows 10** 上测试。所有钩子都使用 POSIX 兼容模式（`grep -E`，不是 `grep -P`），并为缺失工具提供回退。在 macOS 和 Linux 上无需修改即可运行。

## 社区

- **讨论** — 在 [GitHub Discussions](https://github.com/Donchitos/Claude-Code-Game-Studios/discussions) 提问、分享想法并展示你的作品
- **议题** — 提交 [错误报告和功能请求](https://github.com/Donchitos/Claude-Code-Game-Studios/issues)

---

## 支持此项目

Claude Code Game Studios 是免费且开源的。如果它节省了你的时间，或帮助你发布游戏，可以考虑支持它的持续开发：

<p>
  <a href="https://www.buymeacoffee.com/donchitos3"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"></a>
  &nbsp;
  <a href="https://github.com/sponsors/Donchitos"><img src="https://img.shields.io/badge/GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
</p>

- **[Buy Me a Coffee](https://www.buymeacoffee.com/donchitos3)** — 一次性支持
- **[GitHub Sponsors](https://github.com/sponsors/Donchitos)** — 通过 GitHub 提供周期性支持

赞助将用于维护技能、添加新智能体、跟进 Claude Code 与引擎 API 变化，以及回应社区问题。

---

*专为 Claude Code 打造。持续维护与扩展中——欢迎通过 [GitHub Discussions](https://github.com/Donchitos/Claude-Code-Game-Studios/discussions) 参与贡献。*

## 许可证

MIT 许可证。详见 [LICENSE](LICENSE)。
