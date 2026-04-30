---
name: hotfix
description: "绕过正常冲刺流程、保留完整审计轨迹的紧急修复工作流。创建 hotfix 分支，跟踪审批，并确保修复被正确回移植。"
argument-hint: "[bug-id 或描述]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task
---

> **仅限显式调用**：只有当用户通过 `/hotfix` 明确请求时，此技能才应运行。不要基于上下文匹配自动调用。

## 第 1 阶段：评估严重性

阅读 bug 描述或 ID。确定严重性：

- **S1（关键）**：游戏无法游玩、数据丢失、安全漏洞 — 立即 hotfix
- **S2（重大）**：重要功能损坏，但存在变通方案 — 24 小时内 hotfix
- 如果严重性是 S3 或更低，则建议改用正常的 bug 修复工作流并停止。

---

## 第 2 阶段：创建 Hotfix 记录

起草 hotfix 记录：

```markdown
## Hotfix: [简短描述]
日期: [日期]
严重性: [S1/S2]
报告人: [发现问题的人]
状态: 进行中

### 问题
[对损坏内容及玩家影响的清晰描述]

### 根本原因
[在调查期间填写]

### 修复
[在实施期间填写]

### 测试
[测试了什么以及如何测试]

### 审批
- [ ] 已由 lead-programmer 评审修复
- [ ] 回归测试通过（qa-tester）
- [ ] 发布获批（producer）

### 回滚计划
[如果修复引发新问题，如何还原]
```

询问："我可以把它写入 `production/hotfixes/hotfix-[date]-[short-name].md` 吗？"

如果可以，写入该文件，并在需要时创建目录。

---

## 第 3 阶段：创建 Hotfix 分支

如果 git 已初始化，创建 hotfix 分支：

```
git checkout -b hotfix/[short-name] [release-tag-or-main]
```

---

## 第 4 阶段：调查并实施

专注于解决问题所需的最小改动。不要在 hotfix 旁边重构、清理或添加功能。

通过针对受影响系统运行定向测试来验证修复。检查相邻系统中的回归。

用根本原因、修复细节和测试结果更新 hotfix 记录。

---

## 第 5 阶段：收集审批

并行使用 Task 工具请求签署：

- `subagent_type: lead-programmer` — 评审修复的正确性及副作用
- `subagent_type: qa-tester` — 在受影响系统上运行定向回归测试
- `subagent_type: producer` — 批准部署时机和沟通计划

---

## 第 6 阶段：摘要

输出摘要，包含：严重性、根本原因、已应用的修复、测试状态，以及部署前仍需哪些审批。

### 规则
- Hotfix 必须是修复问题的最小变更 — 不要清理、不要重构、不要做“既然都在这里了”的改动
- 每个 hotfix 在部署前都必须记录回滚计划
- Hotfix 分支必须同时合并到发布分支和开发分支
- 所有 hotfix 都需要在 48 小时内进行事故后评审
- 如果修复复杂到需要超过 4 小时，则升级给 technical-director 以决定范围

---

## 第 7 阶段：后续步骤

判定：**COMPLETE** — hotfix 已应用并回移植。

在修复获批并合并后：

- 运行 `/smoke-check` 以验证关键路径仍然完整。
- 在合并到 main 之前，对 hotfix diff 运行 `/code-review`。
- 在 48 小时内安排一次事故后评审。