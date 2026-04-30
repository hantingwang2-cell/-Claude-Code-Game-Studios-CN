---
name: tech-debt
description: "跟踪、分类和优先排序代码库中的技术债务。扫描债务指标，维护债务登记表，并推荐偿还计划。"
argument-hint: "[scan|add|prioritize|report]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
---

## 阶段 1：解析子命令

从参数中确定模式：

- `scan` — 扫描代码库中的技术债务指标
- `add` — 手动添加新的技术债务条目
- `prioritize` — 重新优先排序现有的债务登记表
- `report` — 生成当前债务状态的摘要报告

如果未提供子命令，输出用法说明并停止。判定：**FAIL** — 缺少必需的子命令。

---

## 阶段 2A：扫描模式

搜索代码库中的债务指标：

- `TODO` 注释（计数并分类）
- `FIXME` 注释（这些是伪装成债务的 bug）
- `HACK` 注释（需要适当解决方案的变通方法）
- `@deprecated` 标记
- 重复的代码块（多个文件中的相似模式）
- 超过 500 行的文件（潜在的上帝对象）
- 超过 50 行的函数（潜在的复杂性）

对每个发现进行分类：

- **架构债务 (Architecture Debt)**：错误的抽象、缺失的模式、耦合问题
- **代码质量债务 (Code Quality Debt)**：重复、复杂性、命名、缺失类型
- **测试债务 (Test Debt)**：缺失测试、不稳定测试、未测试的边缘情况
- **文档债务 (Documentation Debt)**：缺失文档、过时文档、未记录的 API
- **依赖债务 (Dependency Debt)**：过时的包、已弃用的 API、版本冲突
- **性能债务 (Performance Debt)**：已知的慢路径、未优化的查询、内存问题

向用户展示发现结果。

询问："我可以将这些发现写入 `docs/tech-debt-register.md` 吗？"

如果是，更新登记表（追加新条目，不覆盖现有条目）。判定：**COMPLETE** — 扫描发现已写入登记表。

如果否，在此停止。判定：**BLOCKED** — 用户拒绝写入。

---

## 阶段 2B：添加模式

提示输入：描述、类别、受影响的文件、预估修复工作量、如果不修复的影响。

向用户展示新条目。

询问："我可以将此条目追加到 `docs/tech-debt-register.md` 吗？"

如果是，追加条目。判定：**COMPLETE** — 条目已添加到登记表。

如果否，在此停止。判定：**BLOCKED** — 用户拒绝写入。

---

## 阶段 2C：优先排序模式

读取 `docs/tech-debt-register.md` 中的债务登记表。

按以下公式为每个项目评分：`(不修复的影响 × 遇到频率) / 修复工作量`

按优先级分数重新排序登记表，并推荐哪些项目应包含在下一个冲刺中。

向用户展示重新优先排序的登记表。

询问："我可以将重新优先排序的登记表写回 `docs/tech-debt-register.md` 吗？"

如果是，写入更新的文件。判定：**COMPLETE** — 登记表已重新优先排序并保存。

如果否，在此停止。判定：**BLOCKED** — 用户拒绝写入。

---

## 阶段 2D：报告模式

读取债务登记表。生成摘要统计信息：

- 按类别划分的总项目数
- 总预估修复工作量
- 自上次报告以来添加与解决的项目数
- 趋势方向（增长 / 稳定 / 缩减）

标记在登记表中停留超过 3 个冲刺的任何项目。

向用户输出报告。此模式为只读 — 不写入任何文件。判定：**COMPLETE** — 债务报告已生成。

---

## 阶段 3：后续步骤

- 运行 `/sprint-plan` 将高优先级债务项目安排到下一个冲刺中。
- 在每个冲刺开始时运行 `/tech-debt report` 以跟踪债务随时间的趋势。

### 债务登记表格式

```markdown
## Technical Debt Register
Last updated: [Date]
Total items: [N] | Estimated total effort: [T-shirt sizes summed]

| ID | Category | Description | Files | Effort | Impact | Priority | Added | Sprint |
|----|----------|-------------|-------|--------|--------|----------|-------|--------|
| TD-001 | [Cat] | [Description] | [files] | [S/M/L/XL] | [Low/Med/High/Critical] | [Score] | [Date] | [Sprint to fix or "Backlog"] |
```

### 规则
- 技术债务本身并不坏 — 它是一种工具。登记表跟踪有意识的决策。
- 每个债务条目必须解释为什么接受它（截止日期、原型、缺失信息）
- "扫描"应至少每个冲刺运行一次以捕获新债务
- 超过 3 个冲刺没有行动的项目应该被修复或有意识地接受并记录原因
