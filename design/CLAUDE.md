# 设计目录 / Design Directory

在此目录中撰写或编辑文件时，请遵循以下标准。

## GDD 文件 (`design/gdd/`)

每个 GDD 都必须按以下顺序包含全部 **8 个必需章节**：
1. Overview —— 单段摘要
2. Player Fantasy —— 期望传达的感受与体验
3. Detailed Rules —— 明确无歧义的机制规则
4. Formulas —— 使用变量定义全部数学公式
5. Edge Cases —— 对异常情形的处理
6. Dependencies —— 列出其他依赖系统
7. Tuning Knobs —— 标识可配置数值
8. Acceptance Criteria —— 可验证的成功条件

**文件命名：** `[system-slug].md`（例如 `movement-system.md`、`combat-system.md`）

**系统索引：** `design/gdd/systems-index.md` —— 新增 GDD 时要同步更新。

**设计顺序：** Foundation → Core → Feature → Presentation → Polish

**校验：** 完成任意 GDD 后运行 `/design-review [path]`。
完成一组相关 GDD 后运行 `/review-all-gdds`。

## Quick Specs (`design/quick-specs/`)

适用于数值调优、小型机制或平衡调整的轻量规格文档。
使用 `/quick-design` 来撰写。

## UX Specs (`design/ux/`)

- 单屏规格：`design/ux/[screen-name].md`
- HUD 设计：`design/ux/hud.md`
- 交互模式库：`design/ux/interaction-patterns.md`
- 无障碍需求：`design/ux/accessibility-requirements.md`

使用 `/ux-design` 来撰写。在交给 `/team-ui` 之前，先用 `/ux-review` 校验。
