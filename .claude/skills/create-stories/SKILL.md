---
name: create-stories
description: "将单个史诗项拆分为可实现的故事项文件。读取史诗项、其 GDD、适用的 ADR，以及控制清单。每个故事项都嵌入其 GDD 需求 TR-ID、ADR 指导、验收标准、故事类型和测试证据路径。每个史诗项在 /create-epics 之后运行。"
argument-hint: "[epic-slug | epic-path] [--review full|lean|solo]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
context: fork
agent: lead-programmer
---

# 创建故事项

一个故事项是一种单个可实现的行为——足够小，可以在一次聚焦会话中完成，自包含，并且能够完整追溯到一条 GDD 需求和一项 ADR 决策。开发者接手的是故事项。架构师定义的是史诗项。

**按每个史诗项运行此技能**，不要按层运行。先对 Foundation 史诗项运行，再对 Core，依此类推——按依赖顺序进行。

**输出：** `production/epics/[epic-slug]/story-NNN-[slug].md` 文件

**上一步：** `/create-epics [system]`
**故事项存在后的下一步：** `/story-readiness [story-path]` 然后 `/dev-story [story-path]`

---

## 1. 解析参数

如果存在，提取 `--review [full|lean|solo]` 并将其存为本次运行的审查模式覆盖（参见 `.claude/docs/director-gates.md`）。

- `/create-stories [epic-slug]` —— 例如 `/create-stories combat`
- `/create-stories production/epics/combat/EPIC.md` —— 也接受完整路径
- 无参数——询问："你想把哪个史诗项拆分成故事项？"
  Glob `production/epics/*/EPIC.md` 并列出可用史诗项及其状态。

---

## 2. 为此史诗项加载全部内容

完整读取：

- `production/epics/[epic-slug]/EPIC.md` —— 史诗项概览、适用 ADR、GDD 需求表
- 该史诗项的 GDD（`design/gdd/[filename].md`）——完整读取 8 个部分，尤其是验收标准、公式和边界情况
- 史诗项中列出的所有适用 ADR —— 读取 Decision、Implementation Guidelines、Engine Compatibility 和 Engine Notes 部分
- `docs/architecture/control-manifest.md` —— 提取该史诗项层级的规则；记录标题中的 Manifest Version 日期
- `docs/architecture/tr-registry.yaml` —— 加载此系统的所有 TR-ID

报告："已加载史诗项 [name]、GDD [filename]、[N] 个适用 ADR、控制清单 v[date]。"

---

## 3. 按类型对故事项分类

**故事类型分类**——根据其验收标准为每个故事项分配一种类型：

| 故事类型 | 在标准引用以下内容时分配…… |
|---|---|
| **逻辑** | 公式、数值阈值、状态转换、AI 决策、计算 |
| **集成** | 两个或更多系统交互、跨边界信号、保存/加载往返 |
| **视觉/手感** | 动画行为、VFX、“感觉响应迅速”、时序、屏幕震动、音频同步 |
| **UI** | 菜单、HUD 元素、按钮、屏幕、对话框、工具提示 |
| **配置/数据** | 平衡调参、仅数据文件变更——无新的代码逻辑 |

混合故事项：分配承载最高实现风险的类型。
该类型决定了在 `/story-done` 关闭故事项之前所需的测试证据。

---

## 4. 将 GDD 拆解为故事项

对于每一条 GDD 验收标准：

1. 将需要相同核心实现的相关标准分组
2. 每个分组 = 一个故事项
3. 故事项排序：基础行为先，边界情况后，UI 最后

**故事项大小规则：** 一个故事项 = 一次聚焦会话（约 2-4 小时）。如果一组标准需要更久，则拆成两个故事项。

对于每个故事项，确定：
- **GDD 需求**：它满足哪条验收标准？
- **TR-ID**：在 `tr-registry.yaml` 中查找。使用稳定 ID。如果没有匹配，使用 `TR-[system]-???` 并发出警告。
- **适用 ADR**：哪个 ADR 规定了如何实现它？
  - `Status: Accepted` → 正常嵌入
  - `Status: Proposed` → 将故事项 `Status` 设为 `Blocked`，并注明："BLOCKED: ADR-NNNN is Proposed — run `/architecture-decision` to advance it"
- **故事类型**：来自第 3 步分类
- **引擎风险**：来自 ADR 的 Knowledge Risk 字段

---

## 4b. QA 负责人故事项就绪阶段门检查

在拆解完所有故事项（第 4 步完成）但在向用户展示以获取写入批准之前，通过 Task 以阶段门 **QL-STORY-READY**（`.claude/docs/director-gates.md`）spawn `qa-lead`。

传入：完整故事项列表、验收标准、故事类型和 TR-ID；以及该史诗项的 GDD 验收标准作为参考。

呈现 QA 负责人的评估。对于每个被标记为 GAPS 或 INADEQUATE 的故事项，在继续之前修订验收标准——带有不可测试标准的故事项无法被正确实现。待所有故事项都达到 ADEQUATE 后，进入第 5 步。

---

## 5. 将故事项呈现给审查

在写入任何文件之前，先呈现完整的故事项列表：

```
## 史诗项的故事项：[name]

故事项 001: [title] — 逻辑 — ADR-NNNN
  覆盖：TR-[system]-001 ([需求的一行摘要])
  所需测试：tests/unit/[system]/[slug]_test.[ext]

故事项 002: [title] — 集成 — ADR-MMMM
  覆盖：TR-[system]-002, TR-[system]-003
  所需测试：tests/integration/[system]/[slug]_test.[ext]

故事项 003: [title] — 视觉/手感 — ADR-NNNN
  覆盖：TR-[system]-004
  所需证据：production/qa/evidence/[slug]-evidence.md

[共 N 个故事项：N 个逻辑，N 个集成，N 个视觉/手感，N 个 UI，N 个配置/数据]
```

询问："我可以把这 [N] 个故事项写入 `production/epics/[epic-slug]/` 吗？"

---

## 6. 写入故事文件

对于每个故事项，写入 `production/epics/[epic-slug]/story-[NNN]-[slug].md`：

```markdown
# 故事项 [NNN]: [title]

> **史诗项**: [epic name]
> **状态**: Ready
> **层级**: [Foundation / Core / Feature / Presentation]
> **类型**: [Logic | Integration | Visual/Feel | UI | Config/Data]
> **Manifest Version**: [control-manifest.md 标题中的日期]

## 上下文

**GDD**: `design/gdd/[filename].md`
**需求**: `TR-[system]-NNN`
*(需求文本位于 `docs/architecture/tr-registry.yaml` 中——在审查时要重新读取)*

**ADR 适用实现**: [ADR-NNNN: title]
**ADR 决策摘要**: [1-2 句关于该 ADR 决定了什么的摘要]

**引擎**: [name + version] | **风险**: [LOW / MEDIUM / HIGH]
**引擎说明**: [来自 ADR 的 Engine Compatibility 部分——后截止日期 API、需要验证]

**控制清单规则（此层级）**:
- 必需：[相关必需模式]
- 禁止：[相关禁止模式]
- 护栏：[相关性能护栏]

---

## 验收标准

*来自 GDD `design/gdd/[filename].md`，并限定到此故事项：*

- [ ] [标准 1 —— 直接来自 GDD]
- [ ] [标准 2]
- [ ] [如适用，性能标准]

---

## 实现说明

*基于 ADR-NNNN 的 Implementation Guidelines 派生：*

[来自 ADR 的具体、可执行指导。不要以会改变含义的方式进行意译。这是程序员读来替代 ADR 的内容。]

---

## 不在范围内

*由相邻故事项处理——不要在此实现：*

- [Story NNN+1]: [它处理的内容]

---

## 测试证据

**故事类型**: [type]
**所需证据**:
- 逻辑：`tests/unit/[system]/[story-slug]_test.[ext]` —— 必须存在且通过
- 集成：`tests/integration/[system]/[story-slug]_test.[ext]` 或试玩文档
- 视觉/手感：`production/qa/evidence/[story-slug]-evidence.md` + 签字确认
- UI：`production/qa/evidence/[story-slug]-evidence.md` 或交互测试
- 配置/数据：烟测通过（`production/qa/smoke-*.md`）

**状态**: [ ] 尚未创建

---

## 依赖

- 依赖于：[Story NNN-1 必须是 DONE，或 "None"]
- 解锁：[Story NNN+1，或 "None"]
```

### 也更新 `production/epics/[epic-slug]/EPIC.md`

将 "Stories: Not yet created" 这一行替换为一个已填充的表格：

```markdown
## 故事项

| # | Story | Type | Status | ADR |
|---|-------|------|--------|-----|
| 001 | [title] | Logic | Ready | ADR-NNNN |
| 002 | [title] | Integration | Ready | ADR-MMMM |
```

---

## 7. 写入后

告诉用户：

"[N] 个故事项已写入 `production/epics/[epic-slug]/`。

开始实现时：
1. 运行 `/story-readiness [story-path]` 以确认第一个故事项已就绪
2. 运行 `/dev-story [story-path]` 来实现它
3. 在实现后运行 `/code-review [changed files]`
4. 运行 `/story-done [story-path]` 以关闭它

按顺序处理故事项——每个故事项的 `Depends on:` 字段会告诉你在开始之前必须完成什么。"

---

## 协作协议

1. **先读后呈现**——在展示故事项列表之前，静默加载所有输入
2. **只问一次**——一次性呈现该史诗项的所有故事项，而不是逐个呈现
3. **对被阻塞的故事项发出警告**——在写入之前标记任何带有 Proposed ADR 的故事项
4. **先询问再写入**——在写入文件前获取完整故事项集合的批准
5. **不做发明**——验收标准来自 GDD，实施说明来自 ADR，规则来自清单
6. **绝不开始实现**——此技能止步于故事文件层级

写入之后（或拒绝之后）：

- **Verdict: COMPLETE** —— [N] 个故事项已写入 `production/epics/[epic-slug]/`。运行 `/story-readiness` → `/dev-story` 以开始实现。
- **Verdict: BLOCKED** —— 用户拒绝。未写入任何故事文件。