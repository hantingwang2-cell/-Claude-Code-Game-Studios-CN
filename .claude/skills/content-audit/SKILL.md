---
name: content-audit
description: "审计 GDD 指定的内容数量与已实现内容的对比。识别计划内容与已构建内容的差异。"
argument-hint: "[系统名称 | --summary | (无参数 = 完整审计)]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
agent: producer
---

当此技能被调用时：

解析参数：
- 无参数 → 对所有系统进行完整审计
- `[系统名称]` → 仅审计该单个系统
- `--summary` → 仅生成摘要表格，不写入文件

---

## 阶段 1 — 上下文收集

1. **读取 `design/gdd/systems-index.md`** 获取完整的系统列表、它们的
   类别以及 MVP/优先级层级。

2. **L0 预扫描**：在完整读取任何 GDD 之前，对所有 GDD 文件 Grep 搜索
   `## Summary` 部分以及常见的内容计数关键词：
   ```
   Grep pattern="(## Summary|N enemies|N levels|N items|N abilities|enemy types|item types)" glob="design/gdd/*.md" output_mode="files_with_matches"
   ```
   对于单系统审计：跳过此步骤，直接进行完整读取。
   对于完整审计：仅完整读取匹配到内容计数关键词的 GDD。
   没有内容计数语言的 GDD（纯机制 GDD）标注为
   "无可审计的内容计数"，无需完整读取。

3. **完整读取范围内的 GDD 文件**（如果给定了系统名称，则读取该单个系统的 GDD）。

4. **对于每个 GDD，提取明确的内容计数或列表。** 查找以下模式：
   - "N enemies" / "enemy types:" / 命名敌人列表
   - "N levels" / "N areas" / "N maps" / "N stages"
   - "N items" / "N weapons" / "N equipment pieces"
   - "N abilities" / "N skills" / "N spells"
   - "N dialogue scenes" / "N conversations" / "N cutscenes"
   - "N quests" / "N missions" / "N objectives"
   - 任何明确的枚举列表（命名内容项的项目符号列表）

4. **从提取的数据构建内容清单表**：

   | 系统 | 内容类型 | 指定数量/列表 | 来源 GDD |
   |------|---------|--------------|----------|

   注意：如果 GDD 定性描述了内容但未给出数量，记录为
   "未指定"并标记 — 未指定的数量是值得注意的设计缺口。

---

## 阶段 2 — 实现扫描

对于阶段 1 中找到的每种内容类型，扫描相关目录以统计
已实现的内容。使用 Glob 和 Grep 定位文件。

**关卡 / 区域 / 地图：**
- Glob `assets/**/*.tscn`, `assets/**/*.unity`, `assets/**/*.umap`
- Glob `src/**/*.tscn`, `src/**/*.unity`
- 在名为 `levels/`、`areas/`、`maps/`、
  `worlds/`、`stages/` 的子目录中查找场景文件
- 统计看起来是关卡/场景定义的唯一文件（不包括 UI 场景）

**敌人 / 角色 / NPC：**
- Glob `assets/data/**/enemies/**`, `assets/data/**/characters/**`
- Glob `src/**/enemies/**`, `src/**/characters/**`
- 查找定义实体属性的 `.json`、`.tres`、`.asset`、`.yaml` 数据文件
- 在角色子目录中查找场景/预制体文件

**物品 / 装备 / 战利品：**
- Glob `assets/data/**/items/**`, `assets/data/**/equipment/**`,
  `assets/data/**/loot/**`
- 查找 `.json`、`.tres`、`.asset` 数据文件

**能力 / 技能 / 法术：**
- Glob `assets/data/**/abilities/**`, `assets/data/**/skills/**`,
  `assets/data/**/spells/**`
- 查找 `.json`、`.tres`、`.asset` 数据文件

**对话 / 会话 / 过场动画：**
- Glob `assets/**/*.dialogue`, `assets/**/*.csv`, `assets/**/*.ink`
- 在 `assets/data/` 中 Grep 搜索对话数据文件

**任务 / 关卡任务：**
- Glob `assets/data/**/quests/**`, `assets/data/**/missions/**`
- 查找 `.json`、`.yaml` 定义文件

**引擎特定说明（在报告中注明）：**
- 计数是近似值 — 该技能无法完美解析每种引擎
  格式或区分仅编辑器文件与发布内容
- 场景文件可能包括游戏玩法内容和系统/UI 场景；扫描
  统计所有匹配项并注明此警告

---

## 阶段 3 — 差距报告

生成差距表：

```
| 系统 | 内容类型 | 指定数量 | 发现数量 | 差距 | 状态 |
|------|---------|---------|---------|-----|------|
```

**状态类别：**
- `COMPLETE` — 发现数量 ≥ 指定数量（100%+）
- `IN PROGRESS` — 发现数量是指定数量的 50–99%
- `EARLY` — 发现数量是指定数量的 1–49%
- `NOT STARTED` — 发现数量为 0

**优先级标记：**
如果满足以下条件，在报告中将系统标记为 `HIGH PRIORITY`：
- 状态为 `NOT STARTED` 或 `EARLY`，且
- 该系统在系统索引中标记为 MVP 或 Vertical Slice，或
- 系统索引显示该系统阻塞了下游系统

**摘要行：**
- 指定的内容项总数（所有"指定数量"列值的总和）
- 发现的内容项总数（所有"发现数量"列值的总和）
- 总体差距百分比：`(指定数量 - 发现数量) / 指定数量 * 100`

---

## 阶段 4 — 输出

### 完整审计和单系统模式

向用户展示差距表和摘要。询问："我可以将完整报告写入 `docs/content-audit-[YYYY-MM-DD].md` 吗？"

如果同意，写入文件：

```markdown
# 内容审计 — [日期]

## 摘要
- **指定总数**：[M] 个系统中的 [N] 个内容项
- **发现总数**：[N]
- **差距**：[N] 个项目（[X%] 未实现）
- **范围**：[完整审计 | 系统：名称]

> 注意：计数是基于文件扫描的近似值。
> 审计无法区分发布内容与编辑器/测试资源。
> 建议对任何 HIGH PRIORITY 差距进行人工验证。

## 差距表

| 系统 | 内容类型 | 指定数量 | 发现数量 | 差距 | 状态 |
|------|---------|---------|---------|-----|------|

## HIGH PRIORITY 差距

[列出标记为 HIGH PRIORITY 的系统及其理由]

## 按系统细分

### [系统名称]
- **GDD**：`design/gdd/[文件].md`
- **已审计的内容类型**：[列表]
- **备注**：[关于此系统扫描准确性的任何警告]

## 建议

将实现工作重点放在：
1. [差距最大的 HIGH PRIORITY 系统]
2. [第二个系统]
3. [第三个系统]

## 未指定的内容计数

以下 GDD 描述了内容但未给出明确的数量。
考虑添加数量以提高可审计性：
[标记为"未指定"的 GDD 和内容类型列表]
```

写入报告后，询问：

> "您想为任何内容差距创建待办事项故事吗？"

如果同意：对于用户选择的每个系统，建议一个故事标题，并根据差距的大小
引导他们使用 `/create-stories [epic-slug]` 或 `/quick-design`。

### --summary 模式

直接在对话中打印差距表和摘要。不写入文件。
结束时提示："运行 `/content-audit` 不带 `--summary` 参数以写入完整报告。"

---

## 阶段 5 — 后续步骤

审计完成后，推荐最有价值的后续行动：

- 如果任何系统为 `NOT STARTED` 且标记为 MVP → "运行 `/design-system [名称]` 在
  实现开始前向 GDD 添加缺失的内容计数。"
- 如果总差距 >50% → "运行 `/sprint-plan` 在即将到来的冲刺中分配内容工作。"
- 如果需要待办事项故事 → "为每个 HIGH PRIORITY 差距运行 `/create-stories [epic-slug]`。"
- 如果使用了 `--summary` → "运行 `/content-audit`（无标志）将完整报告写入 `docs/`。"

结论：**COMPLETE** — 内容审计完成。
