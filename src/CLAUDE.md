# 源码目录 / Source Directory

在此目录中编写或编辑游戏代码时，请遵循以下标准。

## 引擎版本警告 / Engine Version Warning

该 LLM 的训练数据早于当前锁定的引擎版本。
**在使用任何引擎 API 之前，务必先检查 `docs/engine-reference/`。**
不要猜测知识截止日期之后的 API 签名 —— 先查文档。

## 编码标准 / Coding Standards

- 所有公共 API 都需要 doc comments
- Gameplay 数值必须 **data-driven**（外部配置文件），绝不能硬编码
- 为了提高可测试性，优先使用 dependency injection，而不是 singletons
- 每个新系统都需要在 `docs/architecture/` 中有对应的 ADR
- Commits 必须引用相关的 story ID 或设计文档

## 文件路由 / File Routing

根据要编写的文件类型，匹配对应的引擎专长代理。
参见 `CLAUDE.md` → Technical Preferences → Engine Specialists → File Extension Routing。

如果不确定，请使用 `CLAUDE.md` 中配置的主引擎专长代理。

## 测试 / Tests

测试文件位于 `tests/` —— 不要放在 `src/` 中。
如果测试框架尚不存在，运行 `/test-setup` 来搭建。
每个 gameplay system 都应有单元测试，覆盖其公式与边界情况。

## 验证驱动开发 / Verification-Driven Development

在新增 gameplay systems 时先写测试。
UI 变更要通过截图验证。
在标记工作完成前，比较预期输出与实际输出。
