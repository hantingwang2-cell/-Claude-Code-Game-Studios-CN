---
name: balance-check
description: "分析游戏平衡性数据文件、公式和配置，识别异常值、失衡的成长曲线、退化策略以及经济系统失衡。在修改任何与平衡性相关的数据或设计后使用。也可在用户说“balance report”、“check game balance”、“run a balance check”时使用。"
argument-hint: "[system-name|path-to-data-file]"
user-invocable: true
allowed-tools: Read, Glob, Grep
agent: economy-designer
---

## Phase 1: 识别平衡性领域

根据 `$ARGUMENTS[0]` 判断平衡性领域：

- **Combat** → 武器/技能 DPS、击杀时间、伤害类型交互
- **Economy** → 资源产出/消耗、获取速率、物品定价
- **Progression** → XP/战力曲线、空档区、战力尖峰
- **Loot** → 稀有度分布、保底机制、背包压力
- **给定文件路径** → 直接加载该文件，并根据内容推断领域

如果没有参数，询问用户想检查哪个 system。

---

## Phase 2: 读取数据文件

读取 `assets/data/` 和 `design/balance/` 中与所识别领域相关的文件。
记录每个已读取文件——它们将出现在报告的 Data Sources 部分中。

---

## Phase 3: 读取设计文档

读取 `design/gdd/` 中该 system 的 GDD，以了解预期的设计目标、
调参旋钮和期望值范围。这将作为判断“行为是否正确”的基线。

---

## Phase 4: 执行分析

执行领域专用检查：

**Combat balance：**
- 计算所有武器/技能在每个战力层级的 DPS
- 检查每个层级的击杀时间
- 识别是否存在全面压制其他选项的配置（严格更优）
- 检查防御选项是否会形成不可击杀状态
- 验证伤害类型/抗性互动是否平衡

**Economy balance：**
- 映射所有资源来源与消耗项及其流速
- 预测资源随时间的累计情况
- 检查是否存在无限资源循环
- 验证金币消耗是否会随金币生成一同扩展
- 检查是否有物品永远不值得购买

**Progression balance：**
- 绘制 XP 曲线和战力曲线
- 检查空档区（长时间没有有意义成长）
- 检查战力尖峰（能力突然跃升）
- 验证内容门槛是否与预期玩家战力相匹配
- 检查跳关/刷取策略是否破坏预期节奏

**Loot balance：**
- 计算获得每个稀有度层级所需的期望时间
- 检查保底机制数学是否正确
- 验证没有任何战利品在某个阶段是绝对无用的
- 检查背包压力与获取速率是否匹配

---

## Phase 5: 输出分析结果

```
## Balance Check: [System Name]

### Data Sources Analyzed
- [List of files read]

### Health Summary: [HEALTHY / CONCERNS / CRITICAL ISSUES]

### Outliers Detected
| Item/Value | Expected Range | Actual | Issue |
|-----------|---------------|--------|-------|

### Degenerate Strategies Found
- [Strategy description and why it is problematic]

### Progression Analysis
[Graph description or table showing progression curve health]

### Recommendations
| Priority | Issue | Suggested Fix | Impact |
|----------|-------|--------------|--------|

### Values That Need Attention
[Specific values with suggested adjustments and rationale]
```

---

## Phase 6: 修复与验证循环

在展示报告后，询问：

> "Would you like to fix any of these balance issues now?"

如果用户同意：
- 询问先处理哪个问题（按 Recommendations 表中的优先级行引用）
- 引导用户更新 `assets/data/` 中对应数据文件或 `design/balance/` 中的公式
- 每次修复后，提供重新运行相关 balance checks 的选项，以验证没有引入新的异常值
- 如果该修复改动了 GDD 中定义或被 ADR 引用的 tuning knob，提醒用户：
  > "This value is defined in a design document. Run `/propagate-design-change [path]` on the affected GDD to find downstream impacts before committing."

如果用户不同意：
- 总结尚未解决的问题，并建议将报告保存为 `design/balance/balance-check-[system]-[date].md` 以便后续处理

结束时附上：
> "Re-run `/balance-check` after fixes to verify."
