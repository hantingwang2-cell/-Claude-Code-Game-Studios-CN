---
name: regression-suite
description: "将测试覆盖率映射到 GDD 关键路径，识别已修复但缺少回归测试的 bug，标记新功能导致的覆盖率偏移，并维护 tests/regression-suite.md。在实现 bug 修复后或发布门禁前运行。"
argument-hint: "[update | audit | report]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit
---

# Regression Suite 回归测试套件

此技能确保每个 bug 修复都有相应的测试来捕获原始 bug——并且随着游戏的演进，回归测试套件保持最新。它还能检测新功能添加后是否缺少相应的回归覆盖。

回归测试套件不是一个新的测试类别——它是**已存在于 `tests/` 中的测试的精选列表**，这些测试共同覆盖游戏的关键路径和已知故障点。此技能维护该列表。

**输出：** `tests/regression-suite.md`

**何时运行：**
- 修复 bug 后（确认已编写回归测试或识别缺口）
- 发布门禁前（`/gate-check polish` 要求回归测试套件存在）
- 作为冲刺结束的一部分，检测覆盖率偏移

---

## 1. 解析参数

**模式：**
- `/regression-suite update` — 扫描本冲刺的新 bug 修复并检查是否存在回归测试；将新测试添加到套件清单
- `/regression-suite audit` — 对所有 GDD 关键路径与现有测试覆盖率进行全面审计；标记没有回归测试的路径
- `/regression-suite report` — 只读状态报告（不写入）；适用于冲刺评审
- 无参数 — 如果冲刺处于活动状态则运行 `update`，否则运行 `audit`

---

## 2. 加载上下文

### 步骤 2a — 加载现有回归测试套件

读取 `tests/regression-suite.md`（如果存在）。提取：
- 已注册的回归测试总数
- 最后更新日期
- 任何标记为 `STALE` 或 `QUARANTINED` 的测试

如果不存在：记录"未找到回归测试套件——将创建一个。"

### 步骤 2b — 加载测试清单

Glob 所有测试文件：
```
tests/unit/**/*_test.*
tests/integration/**/*_test.*
tests/regression/**/*
```

对于每个文件，记录系统（从目录路径）和文件名。
除非需要进行名称到测试的映射，否则不要读取测试文件内容。

### 步骤 2c — 加载 GDD 关键路径

对于 `audit` 模式：读取 `design/gdd/systems-index.md` 以获取所有系统。
对于每个 MVP 层级的系统，读取其 GDD 并提取：
- 验收标准（Acceptance Criteria）（这些定义了关键路径）
- 公式部分（Formulas）（公式必须有回归测试）
- 边缘情况部分（Edge Cases）（已知边缘情况应该有回归测试）

对于 `update` 模式：跳过完整的 GDD 扫描。改为读取当前冲刺计划和故事文件，查找本冲刺中状态为 Complete 的故事。

### 步骤 2d — 加载已关闭的 bug

Glob `production/qa/bugs/*.md` 并筛选状态为 `Status: Closed` 或 `Status: Fixed` 的 bug。记录：
- bug 所属的故事或系统
- 修复描述中是否提到了回归测试

---

## 3. 映射覆盖率 — 关键路径

仅适用于 `audit` 模式：

对于每个 GDD 验收标准，确定是否存在测试：

1. Grep `tests/unit/[system]/` 和 `tests/integration/[system]/` 查找与标准的关键名词/动词相关的文件名和函数名
2. 分配覆盖率状态：

| 状态 | 含义 |
|--------|---------|
| **COVERED** | 存在针对此标准逻辑的测试文件 |
| **PARTIAL** | 存在测试但未覆盖所有情况（例如仅覆盖正常路径） |
| **MISSING** | 未找到此关键路径的测试 |
| **EXEMPT** | 视觉/手感或 UI 标准——设计上不可自动化 |

3. 将对应于公式或状态机的 MISSING 项提升为**高优先级**缺口——这些是最可能的回归来源。

---

## 4. 映射覆盖率 — 已修复的 bug

对于每个已关闭的 bug：

1. 从 bug 的元数据中提取系统 slug
2. Grep `tests/unit/[system]/` 和 `tests/integration/[system]/` 查找引用 bug ID 或特定失败场景的测试
3. 分配：
   - **HAS REGRESSION TEST** — 找到了能捕获此 bug 的测试
   - **MISSING REGRESSION TEST** — bug 已修复但没有测试防止其再次出现

对于 MISSING REGRESSION TEST 项：
- 将其标记为回归缺口
- 建议测试文件路径：`tests/unit/[system]/[bug-slug]_regression_test.[ext]`
- 注意："没有此测试，此 bug 可能在未来的冲刺中悄然返回。"

---

## 5. 检测覆盖率偏移

当游戏增长但回归测试套件没有增长时，就会发生覆盖率偏移。

检查偏移指标：
- 本冲刺完成的故事在 `tests/` 中没有相应的测试文件
- 自上次回归测试套件更新以来添加到 `systems-index.md` 的新系统
- 自上次回归测试套件更新以来添加或修订的 GDD 部分（如果可用，使用 Grep 查找 GDD 文件修改提示，或询问用户）
- `tests/regression-suite.md` 最后更新日期与当前日期的差距——如果差距 > 2 个冲刺，标记为可能过时

---

## 6. 生成报告和套件清单

### 报告格式（在对话中）

```
## Regression Suite Status 回归测试套件状态

**Mode 模式**: [update | audit | report]
**Existing registered tests 现有已注册测试**: [N]
**Test files scanned 扫描的测试文件**: [N]

### Critical Path Coverage 关键路径覆盖率 (audit mode only 仅审计模式)
| System 系统 | Total ACs 总验收标准 | Covered 已覆盖 | Partial 部分覆盖 | Missing 缺失 | Exempt 豁免 |
|--------|-----------|---------|---------|---------|--------|
| [name] | [N] | [N] | [N] | [N] | [N] |

**Coverage rate (non-exempt) 覆盖率（非豁免）**: [N]%

### Bug Regression Coverage Bug 回归覆盖率
| Bug ID | System 系统 | Severity 严重性 | Has Regression Test? 是否有回归测试？ |
|--------|--------|----------|----------------------|
| BUG-NNN | [system] | S[N] | YES / NO ⚠ |

**Bugs without regression tests 没有回归测试的 bug**: [N]

### Coverage Drift Indicators 覆盖率偏移指标
[列出没有测试覆盖的新系统或故事，或"None detected. 未检测到。"]

### Recommended New Regression Tests 推荐的新回归测试
| Priority 优先级 | System 系统 | Suggested Test File 建议的测试文件 | Covers 覆盖 |
|----------|--------|---------------------|--------|
| HIGH | [system] | `tests/unit/[system]/[slug]_regression_test.[ext]` | BUG-NNN / AC-[N] |
| MEDIUM | [system] | `tests/unit/[system]/[slug]_test.[ext]` | [criterion] |
```

### 套件清单格式（`tests/regression-suite.md`）

清单是一个精选索引——不是测试本身，而是一个注册表，记录哪些测试在发布前应该始终通过：

```markdown
# Regression Suite Manifest 回归测试套件清单

> Last Updated 最后更新: [date]
> Total registered tests 已注册测试总数: [N]
> Coverage 覆盖率: [N]% of GDD critical paths GDD 关键路径

## How to run 如何运行

[引擎特定的命令来运行所有回归测试]

## Registered Regression Tests 已注册的回归测试

### [System Name 系统名称]

| Test File 测试文件 | Test Function (if known) 测试函数（如果已知） | Covers 覆盖 | Added 添加时间 |
|-----------|--------------------------|--------|-------|
| `tests/unit/[system]/[file]_test.[ext]` | `test_[scenario]` | AC-N / BUG-NNN | [date] |

## Known Gaps 已知缺口

应该存在但尚不存在的测试：

| Priority 优先级 | System 系统 | Suggested Path 建议路径 | Covers 覆盖 | Reason Not Yet Written 尚未编写的原因 |
|----------|--------|----------------|--------|------------------------|
| HIGH | [system] | `tests/unit/[system]/[path]` | BUG-NNN | Bug fixed without test 修复 bug 时未编写测试 |

## Quarantined Tests 隔离的测试

不稳定或已禁用的测试（不在 CI 中运行）：

| Test File 测试文件 | Function 函数 | Reason 原因 | Quarantined Since 隔离时间 |
|-----------|----------|--------|-------------------|
| (none) | | | |
```

---

## 7. 写入输出

询问："我可以使用当前的回归测试套件清单写入/更新 `tests/regression-suite.md` 吗？"

对于 `update` 模式：追加新条目；永远不要删除现有条目（使用 `Edit` 进行有针对性的插入）。
对于 `audit` 模式：使用更新的覆盖率数据重写完整清单。
对于 `report` 模式：不写入任何内容。

写入后（如果批准）：

- 对于每个高优先级缺口："考虑在下一个冲刺之前创建缺失的回归测试。运行 `/test-helpers` 来搭建测试文件脚手架。"
- 如果 bug 回归缺口 > 0："没有回归测试，这些 bug 可能会悄然返回。下一个冲刺应该包含一个编写缺失测试的故事。"
- 如果检测到覆盖率偏移："回归测试套件可能正在偏移。考虑在下一个冲刺边界运行 `/regression-suite audit`。"

结论：**COMPLETE 完成** — 回归测试套件已更新。（如果用户拒绝写入：结论：**BLOCKED 阻塞**。）

---

## 协作协议

- **永远不要从清单中删除现有的回归测试**，除非获得明确的用户批准——删除一个故意编写的测试本身就是一个回归风险
- **缺口是建议性的，不是阻塞性的** — 清楚地显示它们，但不要阻止其他工作继续进行（除非在发布门禁处，此时需要回归测试套件）
- **隔离不是删除** — 具有间歇性故障的测试应该被隔离（在清单中注明）但不删除；它们应该由 `/test-flakiness` 修复
- **写入前询问** — 在创建或更新清单之前始终确认
