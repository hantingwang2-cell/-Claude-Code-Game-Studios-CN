---
name: smoke-check
description: "在 QA 交接前运行关键路径冒烟测试门禁。执行自动化测试套件，验证核心功能，并生成 PASS/FAIL 报告。在 sprint 的故事实现完成后、手动 QA 开始前运行。冒烟测试失败意味着构建版本尚未准备好交付 QA。"
argument-hint: "[sprint | quick | --platform pc|console|mobile|all]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, Write, AskUserQuestion
---

# Smoke Check 冒烟测试

此技能是"实现完成"与"准备好交付 QA"之间的门禁。它运行自动化测试套件，检查测试覆盖率缺口，与开发者批量验证关键路径，并生成 PASS/FAIL 报告。

规则很简单：**未通过冒烟测试的构建版本不得交付 QA。** 将有问题的构建版本交给 QA 会浪费他们的时间并打击团队士气。

**输出：** `production/qa/smoke-[date].md`

---

## 解析参数

参数可以组合使用：`/smoke-check sprint --platform console`

**基础模式**（第一个参数，默认：`sprint`）：
- `sprint` — 针对当前 sprint 的故事进行完整冒烟测试
- `quick` — 跳过覆盖率扫描（阶段 3）和批次 3；用于快速重新检查

**平台标志**（`--platform`，默认：无）：
- `--platform pc` — 添加 PC 特定检查（键盘、鼠标、窗口模式）
- `--platform console` — 添加主机特定检查（手柄、电视安全区、平台认证要求）
- `--platform mobile` — 添加移动端特定检查（触摸、横竖屏、电池/热量行为）
- `--platform all` — 添加所有平台变体；输出每个平台的判定表

如果提供了 `--platform`，阶段 4 会添加平台特定批次，阶段 5 会在总体判定之外输出每个平台的判定表。

---

## 阶段 1：检测测试设置

在运行任何测试之前，先了解环境：

1. **测试框架检查**：验证 `tests/` 目录是否存在。
   如果不存在："在 `tests/` 未找到测试目录。运行 `/test-setup` 来搭建测试基础设施，或者如果测试位于其他位置，请手动创建目录。" 然后停止。

2. **CI 检查**：检查 `.github/workflows/` 是否包含引用测试的工作流文件。在报告中注明是否配置了 CI。

3. **引擎检测**：读取 `.Codex/docs/technical-preferences.md` 并提取 `Engine:` 值。存储此信息以便在阶段 2 中选择测试命令。

4. **冒烟测试列表**：检查 `production/qa/smoke-tests.md` 或 `tests/smoke/` 是否存在。如果找到冒烟测试列表，加载它以便在阶段 4 中使用。如果两者都不存在，冒烟测试将从当前 QA 计划中提取（阶段 4 回退方案）。

5. **QA 计划检查**：glob `production/qa/qa-plan-*.md` 并选择最近修改的文件。如果找到，记录路径 — 它将在阶段 3 和阶段 4 中使用。如果未找到，注明："未找到 QA 计划。在运行冒烟测试前先运行 `/qa-plan sprint` 以获得最佳结果。"

在继续之前报告发现："环境：[引擎]。测试目录：[已找到 / 未找到]。CI 已配置：[是 / 否]。QA 计划：[路径 / 未找到]。"

---

## 阶段 2：运行自动化测试

尝试通过 Bash 运行测试套件。根据阶段 1 中检测到的引擎选择命令：

**Godot 4:**
```bash
godot --headless --script tests/gdunit4_runner.gd 2>&1
```
如果该路径下不存在 GDUnit4 运行器脚本，尝试：
```bash
godot --headless -s addons/gdunit4/GdUnitRunner.gd 2>&1
```
如果两个路径都不存在，注明："未找到 GDUnit4 运行器 — 请确认您的测试框架的运行器路径。"

**Unity:**
Unity 测试需要编辑器，在大多数环境中无法通过 shell 无头运行。检查最近的测试结果工件：
```bash
ls -t test-results/ 2>/dev/null | head -5
```
如果存在测试结果文件（XML 或 JSON），读取最新的一个并解析 PASS/FAIL 计数。如果不存在工件："Unity 测试必须从编辑器或 CI 管道运行。请在继续之前手动确认测试状态。"

**Unreal Engine:**
```bash
ls -t Saved/Logs/ 2>/dev/null | grep -i "test\|automation" | head -5
```
如果未找到匹配的日志："UE 自动化测试必须通过 Session Frontend 或 CI 管道运行。请手动确认测试状态。"

**未知引擎 / 未配置：**
"引擎未在 `.Codex/docs/technical-preferences.md` 中配置。运行 `/setup-engine` 指定引擎，然后重新运行 `/smoke-check`。"

**如果测试运行器在此环境中不可用**（引擎二进制文件不在 PATH 中、未找到运行器脚本等），清楚地报告：

"无法执行自动化测试 — 在 PATH 中未找到引擎二进制文件。状态将记录为 NOT RUN。请从您的本地 IDE 或 CI 管道确认测试结果。未确认的 NOT RUN 被视为 PASS WITH WARNINGS，而非 FAIL — 开发者必须手动确认结果。"

不要将 NOT RUN 视为自动 FAIL。将其记录为警告。开发者在阶段 4 中的手动确认可以解决它。

解析运行器输出并提取：
- 运行的测试总数
- 通过计数
- 失败计数
- 任何失败测试的名称（最多 10 个；如果更多，注明计数）
- 运行器本身的任何崩溃或错误输出

---

## 阶段 3：检查测试覆盖率

按优先级顺序从以下来源提取故事列表：
1. 阶段 1 中找到的 QA 计划（其测试摘要表列出了每个故事的预期测试文件路径）
2. `production/sprints/` 中的当前 sprint 计划（最近修改的文件）
3. 如果传递了 `quick` 参数，完全跳过此阶段并注明："已跳过覆盖率扫描 — 运行 `/smoke-check sprint` 进行完整覆盖率分析。"

对于范围内的每个故事：

1. 从故事的文件路径中提取系统 slug
   （例如，`production/epics/combat/story-001.md` → `combat`）
2. Glob `tests/unit/[system]/` 和 `tests/integration/[system]/`，查找名称包含故事 slug 或密切相关术语的文件
3. 检查故事文件本身是否有 `Test file:` 头字段或"Test Evidence"部分

为每个故事分配覆盖率状态：

| 状态 | 含义 |
|--------|---------|
| **COVERED** | 找到与此故事的系统和范围匹配的测试文件 |
| **MANUAL** | 故事类型为 Visual/Feel 或 UI；找到了测试证据文档 |
| **MISSING** | Logic 或 Integration 故事没有匹配的测试文件 |
| **EXPECTED** | Config/Data 故事 — 不需要测试文件；抽查即可 |
| **UNKNOWN** | 故事文件缺失或不可读 |

MISSING 条目是建议性缺口。它们不会导致 FAIL 判定，但必须在报告中突出显示，并且必须在 `/story-done` 完全关闭这些故事之前解决。

---

## 阶段 4：运行手动冒烟检查

按优先级顺序从以下来源提取冒烟测试检查清单：
1. QA 计划的"Smoke Test Scope"部分（如果在阶段 1 中找到了 QA 计划）
2. `production/qa/smoke-tests.md`（如果存在）
3. `tests/smoke/` 目录内容（如果存在）
4. 下面的标准回退列表（仅在上述都不存在时使用）

根据从 sprint 或 QA 计划中识别的实际系统定制批次 2 和 3。用当前 sprint 故事中的真实机制名称替换括号占位符。

使用 `AskUserQuestion` 进行批量验证。最多保持 3 次调用。

**批次 1 — 核心稳定性（始终运行）：**
```
question: "冒烟测试 — 批次 1：核心稳定性。请验证每一项："
options:
  - "游戏启动到主菜单无崩溃 — PASS"
  - "游戏启动到主菜单无崩溃 — FAIL"
  - "新游戏 / 会话成功启动 — PASS"
  - "新游戏 / 会话成功启动 — FAIL"
  - "主菜单响应所有输入 — PASS"
  - "主菜单响应所有输入 — FAIL"
```

**批次 2 — Sprint 机制和回归（始终运行）：**
```
question: "冒烟测试 — 批次 2：本 sprint 的变更和回归检查："
options:
  - "[本 sprint 的主要机制] — PASS"
  - "[本 sprint 的主要机制] — FAIL: [描述出了什么问题]"
  - "[本 sprint 的第二个显著变更，如有] — PASS"
  - "[本 sprint 的第二个显著变更] — FAIL"
  - "上一个 sprint 的功能仍然正常（无回归）— PASS"
  - "上一个 sprint 的功能 — 发现回归：[简要描述]"
```

**批次 3 — 数据完整性和性能（除非使用 `quick` 参数，否则运行）：**
```
question: "冒烟测试 — 批次 3：数据完整性和性能："
options:
  - "保存 / 加载完成无数据丢失 — PASS"
  - "保存 / 加载 — FAIL: [描述出了什么问题]"
  - "保存 / 加载 — N/A（保存系统尚未实现）"
  - "未观察到新的帧率下降或卡顿 — PASS"
  - "发现帧率下降或卡顿 — FAIL: [在哪里]"
  - "性能 — 本次会话未检查"
```

逐字记录每个响应以用于阶段 5 报告。

**平台批次** *（仅在提供了 `--platform` 参数时运行）*：

**PC 平台**（`--platform pc` 或 `--platform all`）：
```
question: "冒烟测试 — PC 平台：验证平台特定行为："
options:
  - "键盘控制在所有菜单和游戏玩法中正常工作 — PASS"
  - "键盘控制 — FAIL: [描述问题]"
  - "鼠标输入和光标可见性在所有状态下正确 — PASS"
  - "鼠标输入 — FAIL: [描述问题]"
  - "窗口和全屏模式功能正常无图形问题 — PASS"
  - "窗口/全屏 — FAIL: [描述问题]"
  - "分辨率更改正确应用 — PASS"
  - "分辨率更改 — FAIL: [描述问题]"
```

**主机平台**（`--platform console` 或 `--platform all`）：
```
question: "冒烟测试 — 主机平台：验证平台特定行为："
options:
  - "手柄输入对所有操作正常工作 — PASS"
  - "手柄输入 — FAIL: [描述问题]"
  - "UI 适配电视安全区边距（无文本被裁剪）— PASS"
  - "电视安全区 — FAIL: [描述被裁剪的内容]"
  - "未向手柄用户显示仅键盘/鼠标的回退提示 — PASS"
  - "输入提示不一致 — FAIL: [描述]"
  - "游戏从冷启动正确引导（无先前保存）— PASS"
  - "冷启动 — FAIL: [描述问题]"
```

**移动端平台**（`--platform mobile` 或 `--platform all`）：
```
question: "冒烟测试 — 移动端平台：验证平台特定行为："
options:
  - "触摸控制对所有主要操作正常工作 — PASS"
  - "触摸控制 — FAIL: [描述问题]"
  - "游戏正确处理方向更改（竖屏 ↔ 横屏）— PASS"
  - "方向更改 — FAIL: [描述出了什么问题]"
  - "后台 / 前台转换（Home 键）优雅处理 — PASS"
  - "后台/前台 — FAIL: [描述问题]"
  - "目标设备上无明显性能问题（无热节流迹象）— PASS"
  - "移动端性能 — FAIL: [描述问题]"
```

---

## 阶段 5：生成报告

组装完整的冒烟测试报告：

````markdown
## Smoke Check Report 冒烟测试报告
**日期**: [date]
**Sprint**: [sprint 名称 / 编号，或"未识别"]
**引擎**: [engine]
**QA 计划**: [路径，或"未找到 — 先运行 /qa-plan"]
**参数**: [sprint | quick | 空白]

---

### 自动化测试

**状态**: [PASS ([N] 个测试，[N] 个通过) | FAIL ([N] 个失败) |
NOT RUN ([原因])]

[如果 FAIL，列出失败的测试：]
- `[测试名称]` — [运行器输出的简要失败描述]

[如果 NOT RUN：]
"需要手动确认：测试在您的本地 IDE 或 CI 中通过了吗？这将决定自动化测试行是否导致 FAIL 判定。"

---

### 测试覆盖率

| 故事 | 类型 | 测试文件 | 覆盖率状态 |
|-------|------|-----------|----------------|
| [标题] | Logic | `tests/unit/[system]/[slug]_test.[ext]` | COVERED |
| [标题] | Visual/Feel | `tests/evidence/[slug]-screenshots.md` | MANUAL |
| [标题] | Logic | — | MISSING ⚠ |
| [标题] | Config/Data | — | EXPECTED |

**摘要**: [N] 个已覆盖，[N] 个手动，[N] 个缺失，[N] 个预期。

---

### 手动冒烟检查

- [x] 游戏启动无崩溃 — PASS
- [x] 新游戏启动 — PASS
- [x] [核心机制] — PASS
- [ ] [其他检查] — FAIL: [用户的描述]
- [x] 保存 / 加载 — PASS
- [-] 性能 — 本次会话未检查

---

### 缺失的测试证据

在通过 `/story-done` 标记为 COMPLETE 之前必须有测试证据的故事：

- **[故事标题]** (`[路径]`) — Logic 故事没有测试文件。
  预期位置：`tests/unit/[system]/[story-slug]_test.[ext]`

[如果没有：] "所有 Logic 和 Integration 故事都有测试覆盖率。"

---

### 平台特定结果 *（仅在提供了 `--platform` 时）*

| 平台 | 运行的检查 | 通过 | 失败 | 平台判定 |
|----------|-----------|--------|--------|-----------------|
| PC | [N] | [N] | [N] | PASS / FAIL |
| Console | [N] | [N] | [N] | PASS / FAIL |
| Mobile | [N] | [N] | [N] | PASS / FAIL |

**平台备注**: [任何未在通过/失败中捕获的平台特定观察]

任何有一个或多个 FAIL 检查的平台都会导致总体 FAIL 判定。

---

### 判定：[PASS | PASS WITH WARNINGS | FAIL]

[判定规则 — 第一个匹配的规则获胜：]

**FAIL** 如果满足以下任一条件：
- 自动化测试套件运行并报告了一个或多个测试失败
- 任何批次 1（核心稳定性）检查返回 FAIL
- 任何批次 2（主要 sprint 机制或回归检查）返回 FAIL

**PASS WITH WARNINGS** 如果满足以下所有条件：
- 自动化测试 PASS 或 NOT RUN（开发者尚未确认）
- 所有批次 1 和批次 2 冒烟检查 PASS
- 一个或多个 Logic/Integration 故事有 MISSING 测试证据

**PASS** 如果满足以下所有条件：
- 自动化测试 PASS
- 所有批次中的所有冒烟检查 PASS 或 N/A
- 无 MISSING 测试证据条目
````

---

## 阶段 6：写入和门禁

在对话中呈现完整报告，然后询问：

"我可以将此冒烟测试报告写入 `production/qa/smoke-[date].md` 吗？"

仅在批准后写入。

写入后，发布门禁判定：

**如果判定为 FAIL：**

"冒烟测试失败。在解决这些失败之前不要交付给 QA：

[列出每个失败的自动化测试或冒烟检查及一行描述]

修复失败并再次运行 `/smoke-check` 以在 QA 交接前重新门禁。"

**如果判定为 PASS WITH WARNINGS：**

"冒烟测试通过但有警告。构建版本已准备好进行手动 QA。

在对受影响的故事运行 `/story-done` 之前需要解决的建议项：
[列出 MISSING 测试证据条目]

QA 交接：与 qa-tester agent 共享 `production/qa/qa-plan-[sprint].md` 以开始手动验证。"

**如果判定为 PASS：**

"冒烟测试完全通过。构建版本已准备好进行手动 QA。

QA 交接：与 qa-tester agent 共享 `production/qa/qa-plan-[sprint].md` 以开始手动验证。"

---

## 协作协议

- **永远不要将 NOT RUN 视为自动 FAIL** — 将其记录为 NOT RUN 并让开发者手动确认状态。未确认的 NOT RUN 导致 PASS WITH WARNINGS，而非 FAIL。
- **永远不要自动修复失败** — 报告它们并说明必须解决什么。不要尝试编辑源代码或测试文件。
- **PASS WITH WARNINGS 不会阻止 QA 交接** — 它记录建议性缺口供 `/story-done` 跟进。
- **`quick` 参数**跳过阶段 3（覆盖率扫描）和阶段 4 批次 3。在修复特定失败后用于快速重新检查。
- 对所有手动冒烟检查验证使用 `AskUserQuestion`。
- **永远不要在未询问的情况下写入报告** — 阶段 6 在创建任何文件之前需要明确批准。
