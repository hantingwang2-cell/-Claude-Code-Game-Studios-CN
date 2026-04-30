# 升级 Claude Code Game Studios

本指南说明如何将你现有的游戏项目仓库从模板的一个版本升级到下一个版本。

**在你的 git 日志中查找当前版本**：
```bash
git log --oneline | grep -i "release\|setup"
```
或者查看 `README.md` 中的版本徽章。

---

## 目录

- [升级策略](#upgrade-strategies)
- [v0.4.0 → v0.4.1](#v040--v041)
- [v0.3.0 → v0.4.0](#v030--v040)
- [v0.2.0 → v0.3.0](#v020--v030)
- [v0.1.0 → v0.2.0](#v010--v020)

---

## 升级策略

有三种方式引入模板更新。请选择最适合你仓库设置的方式。

### 策略 A - Git 远程合并（推荐）

适用场景：你是从模板克隆的，并且在其基础上有自己的提交。

```bash
# 将模板添加为远程仓库（一次性设置）
git remote add template https://github.com/Donchitos/Claude-Code-Game-Studios.git

# 获取新版本
git fetch template main

# 合并到你的分支
git merge template/main --allow-unrelated-histories
```

Git 只会标记模板和你都修改过的文件中的冲突。逐一解决这些冲突 - 你的游戏内容保留进去，结构性改进也会一并带入。然后提交这次合并。

**提示：** 最可能发生冲突的文件是 `CLAUDE.md` 和
`.claude/docs/technical-preferences.md`，因为你已经在其中填写了引擎和项目设置。保留你的内容；接受结构上的变更。

---

### 策略 B - 挑选性 cherry-pick 特定提交

适用场景：你只想要某个具体功能（例如只要新的 skill，而不是完整更新）。

```bash
git remote add template https://github.com/Donchitos/Claude-Code-Game-Studios.git
git fetch template main

# cherry-pick 你想要的特定提交
git cherry-pick <commit-sha>
```

每个版本的提交 SHA 都列在下面对应的版本章节中。

---

### 策略 C - 手动复制文件

适用场景：你设置模板时没有使用 git（只是下载了 zip）。

1. 将新版本下载或克隆到与你的仓库并排的位置。
2. 直接复制 **“可安全覆盖”** 下列出的文件。
3. 对于 **“谨慎合并”** 下的文件，左右并排打开两个版本，
   手动合并结构变更，同时保留你的内容。

---

## v0.4.0 → v0.4.1

**发布时间：** 2026-03-26
**提交范围：** `04ed5d5..HEAD`
**关键主题：** 与类型无关的 agent、新 skills、skill 修复

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新 skills (1)** | `/consistency-check` - 跨 GDD 实体一致性扫描器 |
| **Skill 修复（全部 team-*）** | 添加无参数保护、正式的 `Verdict: COMPLETE / BLOCKED` 关键词、逐步 `AskUserQuestion` 闸门、相邻区域依赖检查（团队级）、伦理强制（team-live-ops）、带 Phase 跳过的 NO-GO 路径（team-release） |
| **Agent 修复 (4)** | `game-designer`、`systems-designer`、`economy-designer`、`live-ops-designer` 中的与类型无关语言 - 移除了 RPG 专用术语 |

---

### 文件：可安全覆盖

**要新增的文件：**
```
.claude/skills/consistency-check/SKILL.md
```

**可覆盖的现有文件（无用户内容）：**
```
.claude/skills/team-combat/SKILL.md      ← 无参数保护、判定关键词、闸门改进
.claude/skills/team-narrative/SKILL.md   ← 无参数保护、判定关键词、闸门改进
.claude/skills/team-ui/SKILL.md          ← 无参数保护、判定关键词、闸门改进
.claude/skills/team-release/SKILL.md     ← 无参数保护、判定关键词、NO-GO 路径
.claude/skills/team-polish/SKILL.md      ← 无参数保护、判定关键词、闸门改进
.claude/skills/team-audio/SKILL.md       ← 无参数保护、判定关键词、闸门改进
.claude/skills/team-level/SKILL.md       ← 无参数保护、判定关键词、相邻区域检查
.claude/skills/team-live-ops/SKILL.md    ← 无参数保护、判定关键词、伦理强制
.claude/skills/team-qa/SKILL.md          ← 无参数保护、判定关键词、闸门改进
.claude/skills/map-systems/SKILL.md      ← 判定关键词
.claude/skills/create-epics/SKILL.md     ← “我可以写入吗” 协议修复、判定关键词
.claude/skills/create-stories/SKILL.md   ← 判定关键词
.claude/agents/game-designer.md          ← 与类型无关语言
.claude/agents/systems-designer.md       ← 与类型无关语言
.claude/agents/economy-designer.md       ← 与类型无关语言
.claude/agents/live-ops-designer.md      ← 与类型无关语言
```

---

### 文件：谨慎合并

本次发布没有需要手动合并的文件。所有变更都属于没有用户内容的基础设施文件。

---

### 升级后

1. 运行 `/skill-test catalog`，验证所有 skills 都已编入索引。
2. 在任何 skill 编辑后运行 `/skill-test lint [skill-name]`，检查结构合规性。
3. 如果你自定义过任何 team-* skills，请查看更新后的版本 - 现在所有 team-* skills 都必须包含无参数保护和 `Verdict:` 关键词。

---

## v0.3.0 → v0.4.0

**发布时间：** 2026-03-21
**提交范围：** `b1cad29..HEAD`
**关键主题：** 完整 UX/UI 流水线、完整 story 生命周期、棕地采用、全面 QA/测试框架、流水线完整性、29 个新 skills

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新 skills (17)** | `/ux-design`、`/ux-review`、`/help`、`/quick-design`、`/review-all-gdds`、`/story-readiness`、`/story-done`、`/sprint-status`、`/adopt`、`/create-architecture`、`/create-control-manifest`、`/create-epics`、`/create-stories`、`/dev-story`、`/propagate-design-change`、`/content-audit`、`/architecture-review` |
| **新 skills QA (12)** | `/qa-plan`、`/smoke-check`、`/soak-test`、`/regression-suite`、`/test-setup`、`/test-helpers`、`/test-evidence-review`、`/test-flakiness`、`/skill-test`、`/bug-triage`、`/team-live-ops`、`/team-qa` |
| **新 hooks (4)** | `log-agent-stop.sh` - agent 审计轨迹停止；`notify.sh` - Windows toast 通知；`post-compact.sh` - 压缩后会话恢复提醒；`validate-skill-change.sh` - 在 skill 编辑后建议执行 `/skill-test` |
| **新模板 (8)** | `ux-spec.md`、`hud-design.md`、`accessibility-requirements.md`、`interaction-pattern-library.md`、`player-journey.md`、`difficulty-curve.md`，以及 2 个采用计划模板 |
| **新基础设施** | `workflow-catalog.yaml`（7 阶段流水线，由 `/help` 读取）、`docs/architecture/tr-registry.yaml`（稳定 TR-ID）、`production/sprint-status.yaml` 模式 |
| **Skill 更新** | `/gate-check` - 3 个闸门现在需要 UX 工件；Pre-Production 闸门要求 vertical slice（HARD 闸门） |
| **Skill 更新** | `/sprint-plan` - 写入 `sprint-status.yaml`；`/sprint-status` 读取它 |
| **Skill 更新** | `/story-done` - 8 阶段完成审查，更新 story 文件，呈现下一个可准备 story |
| **Skill 更新** | `/design-review` - 移除架构缺口检查（阶段不对） |
| **Skill 更新** | `/team-ui` - 完整 UX 流水线（ux-design → ux-review → team 阶段） |
| **Agent 更新** | 14 个专职 agent - 添加 `memory: project` |
| **Agent 更新** | `prototyper` - `isolation: worktree`（在隔离的 git 分支中处理一次性工作） |
| **模型路由** | 在协调规则中记录了 Haiku/Sonnet/Opus 分层分配；skills 在 frontmatter 中声明其层级 |
| **目录 CLAUDE.md** | 搭建了 `design/CLAUDE.md`、`src/CLAUDE.md`、`docs/CLAUDE.md` - 针对每个目录的路径范围指令 |
| **流水线完整性** | TR-ID 稳定性、manifest 版本化、ADR 状态闸门、TR-ID 作为引用而非引文 |
| **GDD 模板** | 添加了 `## Game Feel` 部分（输入响应、动画目标、打击时刻） |

---

### 文件：可安全覆盖

**要新增的文件：**
```
.claude/skills/ux-design/SKILL.md
.claude/skills/ux-review/SKILL.md
.claude/skills/help/SKILL.md
.claude/skills/quick-design/SKILL.md
.claude/skills/review-all-gdds/SKILL.md
.claude/skills/story-readiness/SKILL.md
.claude/skills/story-done/SKILL.md
.claude/skills/sprint-status/SKILL.md
.claude/skills/adopt/SKILL.md
.claude/skills/create-architecture/SKILL.md
.claude/skills/create-control-manifest/SKILL.md
.claude/skills/create-epics/SKILL.md
.claude/skills/create-stories/SKILL.md
.claude/skills/dev-story/SKILL.md
.claude/skills/propagate-design-change/SKILL.md
.claude/skills/content-audit/SKILL.md
.claude/skills/architecture-review/SKILL.md
.claude/skills/qa-plan/SKILL.md
.claude/skills/smoke-check/SKILL.md
.claude/skills/soak-test/SKILL.md
.claude/skills/regression-suite/SKILL.md
.claude/skills/test-setup/SKILL.md
.claude/skills/test-helpers/SKILL.md
.claude/skills/test-evidence-review/SKILL.md
.claude/skills/test-flakiness/SKILL.md
.claude/skills/skill-test/SKILL.md
.claude/skills/bug-triage/SKILL.md
.claude/skills/team-live-ops/SKILL.md
.claude/skills/team-qa/SKILL.md
.claude/hooks/log-agent-stop.sh
.claude/hooks/notify.sh
.claude/hooks/post-compact.sh
.claude/hooks/validate-skill-change.sh
.claude/docs/workflow-catalog.yaml
.claude/docs/templates/ux-spec.md
.claude/docs/templates/hud-design.md
.claude/docs/templates/accessibility-requirements.md
.claude/docs/templates/interaction-pattern-library.md
.claude/docs/templates/player-journey.md
.claude/docs/templates/difficulty-curve.md
design/CLAUDE.md
src/CLAUDE.md
docs/CLAUDE.md
```

**可覆盖的现有文件（无用户内容）：**
```
.claude/skills/gate-check/SKILL.md
.claude/skills/sprint-plan/SKILL.md
.claude/skills/sprint-status/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/team-ui/SKILL.md
.claude/skills/story-readiness/SKILL.md
.claude/skills/story-done/SKILL.md
.claude/docs/templates/game-design-document.md    ← 添加 Game Feel 部分
README.md
docs/WORKFLOW-GUIDE.md
UPGRADING.md
```

**要覆盖的 Agent 文件**（如果你还没有在其中写入自定义提示）：
```
.claude/agents/prototyper.md         ← 添加 isolation: worktree
.claude/agents/art-director.md       ← 添加 memory: project
.claude/agents/audio-director.md     ← 添加 memory: project
.claude/agents/economy-designer.md   ← 添加 memory: project
.claude/agents/game-designer.md     ← 添加 memory: project
.claude/agents/gameplay-programmer.md ← 添加 memory: project
.claude/agents/lead-programmer.md    ← 添加 memory: project
.claude/agents/level-designer.md     ← 添加 memory: project
.claude/agents/narrative-director.md ← 添加 memory: project
.claude/agents/systems-designer.md   ← 添加 memory: project
.claude/agents/technical-artist.md   ← 添加 memory: project
.claude/agents/ui-programmer.md      ← 添加 memory: project
.claude/agents/ux-designer.md        ← 添加 memory: project
.claude/agents/world-builder.md      ← 添加 memory: project
```

---

### 文件：谨慎合并

#### `.claude/settings.json`

这个版本注册了四个新的 hooks。如果你没有自定义过 `settings.json`，直接覆盖是安全的。否则，手动添加以下 hook 条目：

- `log-agent-stop.sh` - `SubagentStop` 事件（agent 审计轨迹停止）
- `notify.sh` - `Notification` 事件（Windows toast 通知）
- `post-compact.sh` - `PostCompact` 事件（会话恢复提醒）
- `validate-skill-change.sh` - 过滤为 `.claude/skills/` 写入的 `PostToolUse` 事件

#### 已自定义的 agent 文件

如果你已经向 agent `.md` 文件中添加了项目专属知识，请先做 diff，并在适当位置手动添加 `memory: project` 行到 YAML frontmatter。创意和技术总监 agents 会刻意保留 `memory: user` - 只有专职 agents 才使用 `memory: project`。

---

### 新功能

#### 完整 Story 生命周期

Stories 现在拥有由两个 skills 强制执行的正式生命周期：

- **`/story-readiness`** - 在开发者接手前验证 story 是否可实施。检查 Design（已链接 GDD 需求）、Architecture（已接受 ADR）、Scope（标准可测试）、以及 DoD（manifest 版本当前）。判定：READY / NEEDS WORK / BLOCKED。
- **`/story-done`** - 实现后的 8 阶段完成审查。验证每一条验收标准，检查是否偏离 GDD/ADR，提示代码审查，将 story 文件更新为 `Status: Complete`，并呈现下一个就绪 story。

流程：`/story-readiness` → 实现 → `/story-done` → 下一条 story

#### 完整 UX/UI 流水线

- **`/ux-design`** - 按部分引导编写 UX spec。三种模式：screen/flow、HUD 或 interaction pattern library。读取 GDD UI 要求和 player journey。输出到 `design/ux/`。
- **`/ux-review`** - 根据 GDD 对齐、可访问性等级和 pattern library 验证 UX spec。判定：APPROVED / NEEDS REVISION / MAJOR REVISION。
- **`/team-ui`** 更新：Phase 1 现在在视觉设计开始前将 `/ux-design` + `/ux-review` 作为硬闸门运行。

#### 棕地采用

**`/adopt`** 为现有项目按模板格式接入。审计 GDD、ADR、stories、systems-index 和基础设施的内部结构。对缺口分类（BLOCKING/HIGH/MEDIUM/LOW）。构建有序迁移计划。绝不重新生成现有工件 - 只填补缺口。

参数模式：`full | gdds | adrs | stories | infra`

另外：`/design-system retrofit [path]` 和 `/architecture-decision retrofit [path]` 会检测现有文件，并只添加缺失部分。

#### Sprint 跟踪 YAML

`production/sprint-status.yaml` 现在是权威的 story 跟踪格式：
- 由 `/sprint-plan` 写入（初始化所有 stories）以及 `/story-done`（将状态设为 `done`）
- 由 `/sprint-status`（快速快照）和 `/help`（production 阶段按 story 状态）读取
- 状态值：`backlog | ready-for-dev | in-progress | review | done | blocked`
- 如果文件不存在，会优雅回退到 markdown 扫描

#### `/help` - 上下文感知的下一步

`/help` 会读取你当前阶段和进行中的工作，检查哪些工件已完成，并准确告诉你下一步该做什么 - 一个主要必做步骤，再加上可选机会。它不同于 `/start`（仅首次使用）和 `/project-stage-detect`（完整审计）。

#### 全面的 QA 与测试框架

九个新的 QA/测试 skills 覆盖完整测试生命周期：

- **`/test-setup`** - 为你的引擎搭建测试框架和 CI/CD 流水线
- **`/test-helpers`** - 生成引擎专用的测试 helper 库（GDUnit4、NUnit 等）
- **`/qa-plan`** - 为一个 sprint 或功能生成 QA 测试计划，将 stories 按测试类型分类
- **`/smoke-check`** - 在 QA 交接前运行关键路径 smoke test 闸门
- **`/soak-test`** - 生成用于长时间游戏会话的 soak test 方案（稳定性、内存泄漏）
- **`/regression-suite`** - 将测试覆盖映射到 GDD 关键路径，识别缺少回归测试的已修复 bug
- **`/test-evidence-review`** - 对测试文件和人工证据文档进行质量审查
- **`/test-flakiness`** - 通过读取 CI 运行日志检测非确定性测试
- **`/skill-test`** - 验证 skill 文件的结构合规性和行为正确性（三种模式：lint、spec、catalog）

另外新增：**`/bug-triage`** 会重新评估所有打开的 bug 的优先级、严重性和归属。

#### Skill 验证器 (`/skill-test`)

`/skill-test` 是一个用于验证 harness 本身的 meta-skill。编辑任何 skill 文件后都应运行它。三种模式：
- `lint` - 验证 YAML frontmatter 和必需字段
- `spec [skill-name]` - 针对特定 skill 运行行为规范测试
- `catalog` - 检查 `.claude/skills/` 中的所有 skills 是否都已编入 catalog

新的 `validate-skill-change.sh` hook 会在 skill 文件被修改时自动提醒你运行 `/skill-test`。

#### Team Live-Ops 与 Team QA 编排

- **`/team-live-ops`** - 协调 live-ops-designer + economy-designer + community-manager + analytics-engineer，用于上线后内容规划（季节活动、战斗通行证、留存）
- **`/team-qa`** - 协调 qa-lead + qa-tester + gameplay-programmer + producer，执行完整 QA 周期：策略、执行、覆盖和签署

#### 模型层级路由

skills 现在根据任务复杂度明确分配到 Haiku、Sonnet 或 Opus 层级。只读状态检查使用 Haiku；复杂的多文档综合使用 Opus；其余内容默认为 Sonnet。层级分配记录在 `.claude/docs/coordination-rules.md`。

#### 目录 CLAUDE.md 文件

三个新的目录范围 CLAUDE.md 文件（`design/`、`src/`、`docs/`）为在这些目录中工作的 agents 提供路径特定指令。Claude Code 读取该目录下文件时会自动加载这些指令。

---

### 升级后

1. **验证新 hooks** 已注册到 `.claude/settings.json` 中 - 检查全部四个：`log-agent-stop.sh`、`notify.sh`、`post-compact.sh`、`validate-skill-change.sh`。

2. **测试审计轨迹**：启动任意 subagent - start 和 stop 事件都应出现在 `production/session-logs/` 中。

3. **生成 sprint-status.yaml** 如果你处于 active production：
   ```
   /sprint-plan status
   ```

4. **运行 `/adopt`** 如果你有早于此模板版本的现有 GDD 或 ADR - 它会识别需要添加哪些部分，而不会覆盖你的内容。

5. **在任何 skill 编辑后使用 `/skill-test` 验证你的 skills** - 新的 `validate-skill-change.sh` hook 会自动提醒你这样做。

---

## v0.2.0 → v0.3.0

**发布时间：** 2026-03-09
**提交范围：** `e289ce9..HEAD`
**关键主题：** `/design-system` GDD 编写、`/map-systems` 重命名、自定义状态行

### 破坏性变更

#### `/design-systems` 重命名为 `/map-systems`

`/design-systems` skill 为了更清晰起见重命名为 `/map-systems`
（decomposing = *mapping*，不是 *designing*）。

**需要的操作：** 更新任何调用
`/design-systems` 的文档、笔记或脚本。新的调用是 `/map-systems`。

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新 skills** | `/design-system`（分步骤引导式 GDD 编写） |
| **重命名的 skills** | `/design-systems` → `/map-systems`（破坏性重命名） |
| **新文件** | `.claude/statusline.sh`、`.claude/settings.json` 状态行配置 |
| **Skill 更新** | `/gate-check` - 在 PASS 时写入 `production/stage.txt`，新增阶段定义 |
| **Skill 更新** | `brainstorm`、`start`、`design-review`、`project-stage-detect`、`setup-engine` - 交叉引用修复 |
| **Bug 修复** | `log-agent.sh`、`validate-commit.sh` - hook 执行已修复 |
| **文档** | 新增 `UPGRADING.md`，更新 `README.md`，更新 `WORKFLOW-GUIDE.md` |

---

### 文件：可安全覆盖

**要新增的文件：**
```
.claude/skills/design-system/SKILL.md
.claude/statusline.sh
```

**可覆盖的现有文件（无用户内容）：**
```
.claude/skills/map-systems/SKILL.md      ← 原来是 design-systems/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/brainstorm/SKILL.md
.claude/skills/start/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/project-stage-detect/SKILL.md
.claude/skills/setup-engine/SKILL.md
.claude/hooks/log-agent.sh
.claude/hooks/validate-commit.sh
README.md
docs/WORKFLOW-GUIDE.md
UPGRADING.md
```

**删除（由重命名取代）：**
```
.claude/skills/design-systems/   ← 整个目录；已由 map-systems/ 取代
```

---

### 文件：谨慎合并

#### `.claude/settings.json`

新版本增加了一个指向 `.claude/statusline.sh` 的 `statusLine` 配置块。如果你没有自定义过 `settings.json`，直接覆盖是安全的。否则，手动添加此块：

```json
"statusLine": {
  "script": ".claude/statusline.sh"
}
```

---

### 新功能

#### 自定义状态行

`.claude/statusline.sh` 会在终端状态行中显示 7 阶段生产流水线的面包屑：

```
ctx: 42% | claude-sonnet-4-6 | Systems Design
```

在 Production/Polish/Release 阶段，如果存在 `<!-- STATUS -->` 块，它还会显示来自 `production/session-state/active.md` 的当前 Epic/Feature/Task：

```
ctx: 42% | claude-sonnet-4-6 | Production | Combat System > Melee Combat > Hitboxes
```

当前阶段会从项目工件自动检测，或者通过向 `production/stage.txt` 写入阶段名称来固定。

#### `/gate-check` 阶段推进

当确认某个闸门的 PASS 判定后，`/gate-check` 现在会将新的阶段名称写入 `production/stage.txt`。这会立即更新所有未来会话的状态行，而无需手动编辑文件。

---

### 升级后

1. **删除旧的 skill 目录：**
   ```bash
   rm -rf .claude/skills/design-systems/
   ```

2. **通过启动 Claude Code 会话测试状态行** - 你应该会在终端底部看到阶段面包屑。

3. **验证 hook 执行** 仍然有效：
   ```bash
   bash .claude/hooks/log-agent.sh '{}' '{}'
   bash .claude/hooks/validate-commit.sh '{}' '{}'
   ```

---

## v0.1.0 → v0.2.0

**发布时间：** 2026-02-21
**提交范围：** `ad540fe..e289ce9`
**关键主题：** 上下文韧性、AskUserQuestion 集成、`/map-systems` skill

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新 skills** | `/start`（入门引导）、`/map-systems`（系统分解）、`/design-system`（引导式 GDD 编写） |
| **新 hooks** | `session-start.sh`（恢复）、`detect-gaps.sh`（缺口检测） |
| **新模板** | `systems-index.md`、3 个协作协议模板 |
| **上下文管理** | 重大重写 - 增加了基于文件的状态策略 |
| **Agent 更新** | 14 个设计/创意 agents - 集成 AskUserQuestion |
| **Skill 更新** | 所有 7 个 `team-*` skills + `brainstorm` - 在阶段转换时使用 AskUserQuestion |
| **CLAUDE.md** | 从约 159 行缩减到约 60 行；文档导入从 10 个减少为 5 个 |
| **Hook 更新** | 所有 8 个 hooks - Windows 兼容性修复、新功能 |
| **文档移除** | `docs/IMPROVEMENTS-PROPOSAL.md`、`docs/MULTI-STAGE-DOCUMENT-WORKFLOW.md` |

---

### 文件：可安全覆盖

这些都是纯基础设施 - 你没有自定义过它们。可直接复制新版本，不会对你的项目内容造成风险。

**要新增的文件：**
```
.claude/skills/start/SKILL.md
.claude/skills/map-systems/SKILL.md
.claude/skills/design-system/SKILL.md
.claude/docs/templates/systems-index.md
.claude/docs/templates/collaborative-protocols/design-agent-protocol.md
.claude/docs/templates/collaborative-protocols/implementation-agent-protocol.md
.claude/docs/templates/collaborative-protocols/leadership-agent-protocol.md
.claude/hooks/detect-gaps.sh
.claude/hooks/session-start.sh
production/session-state/.gitkeep
docs/examples/README.md
.github/ISSUE_TEMPLATE/bug_report.md
.github/ISSUE_TEMPLATE/feature_request.md
.github/PULL_REQUEST_TEMPLATE.md
```

**可覆盖的现有文件（无用户内容）：**
```
.claude/skills/brainstorm/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/project-stage-detect/SKILL.md
.claude/skills/setup-engine/SKILL.md
.claude/skills/team-audio/SKILL.md
.claude/skills/team-combat/SKILL.md
.claude/skills/team-level/SKILL.md
.claude/skills/team-narrative/SKILL.md
.claude/skills/team-polish/SKILL.md
.claude/skills/team-release/SKILL.md
.claude/skills/team-ui/SKILL.md
.claude/hooks/log-agent.sh
.claude/hooks/pre-compact.sh
.claude/hooks/session-stop.sh
.claude/hooks/validate-assets.sh
.claude/hooks/validate-commit.sh
.claude/hooks/validate-push.sh
.claude/rules/design-docs.md
.claude/docs/hooks-reference.md
.claude/docs/skills-reference.md
.claude/docs/quick-start.md
.claude/docs/directory-structure.md
.claude/docs/context-management.md
docs/COLLABORATIVE-DESIGN-PRINCIPLE.md
docs/WORKFLOW-GUIDE.md
README.md
```

**要覆盖的 Agent 文件**（如果你还没有在其中写入自定义提示）：
```
.claude/agents/art-director.md
.claude/agents/audio-director.md
.claude/agents/creative-director.md
.claude/agents/economy-designer.md
.claude/agents/game-designer.md
.claude/agents/level-designer.md
.claude/agents/live-ops-designer.md
.claude/agents/narrative-director.md
.claude/agents/producer.md
.claude/agents/systems-designer.md
.claude/agents/technical-director.md
.claude/agents/ux-designer.md
.claude/agents/world-builder.md
.claude/agents/writer.md
```

如果你*已经*自定义过 agent 提示，请参见下面的“谨慎合并”。

---

### 文件：谨慎合并

这些文件同时包含模板结构和你的项目特定内容。
不要覆盖它们 - 请手动合并变更。

#### `CLAUDE.md`

模板版本从约 159 行缩减到约 60 行。关键结构性变化：删除了 5 个文档导入，因为 Claude Code 本来就会自动加载它们（agent-roster、skills-reference、hooks-reference、rules-reference、review-workflow）。

**应保留你版本中的内容：**
- `## Technology Stack` 部分（你的引擎/语言选择）
- 你做过的任何项目特定补充

**应从新版本采纳的内容：**
- 更精简的 imports 列表（如果存在，删除 5 个冗余的 `@` 导入）
- 更新后的协作协议措辞

#### `.claude/docs/technical-preferences.md`

如果你运行过 `/setup-engine`，这个文件包含你的引擎配置、命名约定和性能预算。请全部保留。模板版本只是空占位符。

#### `.claude/docs/templates/game-concept.md`

轻微结构更新 - 添加了一个指向 `/map-systems` 的 `## Next Steps` 部分。如果你想要更新后的指引，可以把该部分加到你的副本中，但这不是必须的。

#### `.claude/settings.json`

检查新版本是否添加了你想要的任何权限规则。变更很小（schema 更新）。如果你没有自定义 `settings.json`，直接覆盖是安全的。

#### 已自定义的 agent 文件

如果你已经向任何 agent `.md` 文件添加了项目特定知识或自定义行为，请先做 diff，再手动添加新的 AskUserQuestion 集成部分，而不要直接覆盖。每个 agent 中的变更都是一个标准化的协作协议块，位于系统提示的末尾。

---

### 要删除的文件

这些文件在 v0.2.0 中被移除了。如果你的仓库中仍然存在，可以安全删除 - 它们已被更有组织的替代方案取代。

```
docs/IMPROVEMENTS-PROPOSAL.md      → 由 WORKFLOW-GUIDE.md 取代
docs/MULTI-STAGE-DOCUMENT-WORKFLOW.md → 内容已合并到 context-management.md
```

---

### 升级后

1. **运行 `/project-stage-detect`**，验证系统能用新的检测逻辑正确读取你的项目。

2. **如果你还没用过，运行一次 `/start`** - 它现在能正确识别你的阶段，并跳过你已经完成的 onboarding 步骤。

3. **检查 `production/session-state/` 是否存在并已加入 gitignore：**
   ```bash
   ls production/session-state/
   cat .gitignore | grep session-state
   ```

4. **测试 hook 执行** - 如果你在 Windows 上，确认新的 hooks 能在 Git Bash 中无错误运行：
   ```bash
   bash .claude/hooks/detect-gaps.sh '{}' '{}'
   bash .claude/hooks/session-start.sh '{}' '{}'
   ```

---

*每个未来版本都会在这个文件中拥有自己的章节。*