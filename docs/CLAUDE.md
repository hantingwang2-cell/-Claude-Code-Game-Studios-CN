# docs 目录

在此目录中编写或编辑文件时，请遵循以下标准。

## 架构决策记录 (`docs/architecture/`)

使用 ADR 模板：`.claude/docs/templates/architecture-decision-record.md`

**必填章节：** Title、Status、Context、Decision、Consequences、ADR Dependencies、Engine Compatibility、GDD Requirements Addressed

**状态生命周期：** `Proposed` → `Accepted` → `Superseded`
- 绝不要跳过 `Accepted`——引用 `Proposed` 状态 ADR 的故事项会被自动阻塞
- 使用 `/architecture-decision` 通过引导式流程创建 ADR

**TR Registry：** `docs/architecture/tr-registry.yaml`
- 稳定的需求 ID（例如 `TR-MOV-001`），用于将 GDD 需求与故事项关联起来
- 不要重编号已有 ID——只能在末尾追加新 ID
- 由 `/architecture-review` 第 8 阶段更新

**Control Manifest：** `docs/architecture/control-manifest.md`
- 面向程序员的扁平规则清单：按层定义 Required / Forbidden / Guardrails
- 文件头必须包含带日期的 `Manifest Version:`
- 故事项会嵌入此版本；`/story-done` 会检查其是否已过期

**校验：** 完成一组 ADR 后，运行 `/architecture-review`。

## 引擎参考 (`docs/engine-reference/`)

按版本固定的引擎 API 快照。**在使用任何引擎 API 之前，务必先查看这里**——LLM 的训练数据早于当前锁定的引擎版本。

当前引擎：参见 `docs/engine-reference/godot/VERSION.md`
