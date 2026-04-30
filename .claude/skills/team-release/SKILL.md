---
name: team-release
description: "编排发布团队：协调 release-manager、qa-lead、devops-engineer 和 producer，执行从候选版本到部署的完整发布流程。"
argument-hint: "[版本号或 'next']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---
**参数检查：** 如果未提供版本号：
1. 读取 `production/session-state/active.md` 和 `production/milestones/` 中最新的文件（如果存在）以推断目标版本。
2. 如果找到版本：报告"未提供版本参数 — 从里程碑数据推断出 [version]。继续执行。"然后使用 `AskUserQuestion` 确认："即将发布 [version]。是否正确？"
3. 如果无法发现版本：使用 `AskUserQuestion` 询问"应该发布哪个版本号？（例如 v1.0.0）"并等待用户输入后再继续。不要默认使用硬编码的版本字符串。

当此技能被调用时，通过结构化流水线编排发布团队。

**决策点：** 在每个阶段转换时，使用 `AskUserQuestion` 将子代理的提案作为可选选项呈现给用户。在对话中写出代理的完整分析，然后用简洁的标签捕获决策。用户必须批准后才能进入下一阶段。

## 团队组成

- **release-manager** — 发布分支、版本控制、变更日志、部署
- **qa-lead** — 测试签署、回归测试套件、发布质量门禁
- **devops-engineer** — 构建流水线、制品、部署自动化
- **security-engineer** — 发布前安全审计（如果游戏具有在线/多人功能或玩家数据则调用）
- **analytics-engineer** — 验证遥测事件正确触发且仪表板已上线
- **community-manager** — 补丁说明、发布公告、面向玩家的消息传递
- **producer** — 发布/不发布决策、利益相关者沟通、日程安排

## 如何委派

使用 Task 工具将每个团队成员生成为子代理：
- `subagent_type: release-manager` — 发布分支、版本控制、变更日志、部署
- `subagent_type: qa-lead` — 测试签署、回归测试套件、发布质量门禁
- `subagent_type: devops-engineer` — 构建流水线、制品、部署自动化
- `subagent_type: security-engineer` — 针对在线/多人/数据功能的安全审计
- `subagent_type: analytics-engineer` — 遥测事件验证和仪表板就绪状态
- `subagent_type: community-manager` — 补丁说明和发布沟通
- `subagent_type: producer` — 发布/不发布决策、利益相关者沟通
- `subagent_type: network-programmer` — 网络代码稳定性签署（如果游戏具有多人功能则调用）

始终在每个代理的提示中提供完整上下文（版本号、里程碑状态、已知问题）。在流水线允许的情况下并行启动独立代理（例如，阶段 3 的代理可以同时运行）。

## 流水线

### 阶段 1：发布规划
委派给 **producer**：
- 确认所有里程碑验收标准已满足
- 识别从此版本推迟的任何范围项
- 设定目标发布日期并传达给团队
- 输出：带有范围确认的发布授权

### 阶段 2：候选版本
委派给 **release-manager**：
- 从约定的提交切出发布分支
- 在所有相关文件中提升版本号
- 使用 `/release-checklist` 生成发布检查清单
- 冻结分支 — 不允许功能变更，仅限 bug 修复
- 输出：发布分支名称和检查清单

### 阶段 3：质量门禁（并行）
并行委派：
- **qa-lead**：执行完整回归测试套件。测试所有关键路径。验证无 S1/S2 级别 bug。签署质量批准。
- **devops-engineer**：为所有目标平台构建发布制品。验证构建干净且可重现。在 CI 中运行自动化测试。
- **security-engineer** *（如果游戏具有在线功能、多人或玩家数据）*：进行发布前安全审计。审查身份验证、反作弊、数据隐私合规性。签署安全态势批准。
- **network-programmer** *（如果游戏具有多人功能）*：签署网络代码稳定性批准。验证延迟补偿、重连处理和负载下的带宽使用。

### 阶段 4：本地化、性能和分析
委派（如果资源可用，可与阶段 3 并行运行）：
- 验证所有字符串已翻译（如果可用则委派给 **localization-lead**）
- 针对目标运行性能基准测试（如果可用则委派给 **performance-analyst**）
- **analytics-engineer**：验证所有遥测事件在发布构建上正确触发。确认仪表板正在接收数据。检查关键漏斗（新手引导、进度、货币化（如适用））是否已埋点。
- 输出：本地化、性能和分析签署批准

### 阶段 5：发布/不发布决策
委派给 **producer**：
- 收集以下人员的签署批准：qa-lead、release-manager、devops-engineer、security-engineer（如果在阶段 3 中生成）、network-programmer（如果在阶段 3 中生成）和 technical-director
- 评估任何未解决的问题 — 它们是阻塞性的还是可以发布？
- 做出发布/不发布决策
- 输出：带有理由的发布决策

**如果 producer 宣布 NO-GO：**
- 立即呈现决策："PRODUCER: NO-GO — [理由，例如在阶段 3 中发现 S1 级别 bug]。"
- 使用 `AskUserQuestion` 提供选项：
  - 修复阻塞问题并重新运行受影响的阶段
  - 将发布推迟到稍后日期
  - 使用书面理由覆盖 NO-GO（用户必须提供书面理由）
- **完全跳过阶段 6** — 不要打标签、部署到预发布环境、部署到生产环境或生成 community-manager。
- 生成部分报告，总结阶段 1-5 以及跳过的内容（阶段 6）和原因。
- 结论：**BLOCKED** — 发布未部署。

### 阶段 6：部署（如果 GO）
委派给 **release-manager** + **devops-engineer**：
- 在版本控制中打标签
- 使用 `/changelog` 生成变更日志
- 部署到预发布环境进行最终冒烟测试
- 部署到生产环境
- 发布后监控 48 小时

委派给 **community-manager**（与部署并行）：
- 使用 `/patch-notes [version]` 完成补丁说明
- 准备发布公告（商店页面更新、社交媒体、社区帖子）
- 如果有任何 S3+ 级别问题随版本发布，起草已知问题帖子
- 输出：所有面向玩家的发布沟通内容，准备在部署确认后发布

### 阶段 7：发布后
- **release-manager**：生成发布报告（已发布内容、推迟内容、指标）
- **producer**：更新里程碑跟踪，向利益相关者沟通
- **qa-lead**：监控传入的 bug 报告以发现回归问题
- **community-manager**：发布所有面向玩家的沟通内容，监控社区情绪
- **analytics-engineer**：确认实时仪表板健康；如果缺少任何关键事件则发出警报
- 如果发生问题，安排发布后回顾会议

## 错误恢复协议

如果任何生成的代理（通过 Task）返回 BLOCKED、错误或无法完成：

1. **立即呈现**：在继续到依赖阶段之前向用户报告"[AgentName]: BLOCKED — [原因]"
2. **评估依赖关系**：检查被阻塞代理的输出是否被后续阶段所需。如果是，则在没有用户输入的情况下不要越过该依赖点。
3. **通过 AskUserQuestion 提供选项**，包括以下选择：
   - 跳过此代理并在最终报告中注明缺口
   - 以更窄的范围重试
   - 在此停止并首先解决阻塞问题
4. **始终生成部分报告** — 输出已完成的任何内容。永远不要因为一个代理被阻塞而丢弃工作。

常见阻塞问题：
- 输入文件缺失（未找到故事、GDD 缺失）→ 重定向到创建它的技能
- ADR 状态为 Proposed → 不要实施；首先运行 `/architecture-decision`
- 范围过大 → 通过 `/create-stories` 拆分为两个故事
- ADR 和故事之间的指令冲突 → 呈现冲突，不要猜测

## 文件写入协议

所有文件写入（发布检查清单、变更日志、补丁说明、部署脚本）都委派给子代理和子技能。每个都执行"我可以写入 [path] 吗？"协议。此编排器不直接写入文件。

## 输出

涵盖以下内容的摘要报告：发布版本、范围、质量门禁结果、发布/不发布决策、部署状态和监控计划。

结论：**COMPLETE** — 发布已执行并部署。
结论：**BLOCKED** — 发布已停止；发布/不发布决策为 NO 或存在未解决的硬阻塞问题。

## 后续步骤

- 发布后监控仪表板 48 小时。
- 如果发布期间发生重大问题，运行 `/retrospective`。
- 成功部署后将 `production/stage.txt` 更新为 `Live`。
