# Claude Code 游戏工作室 -- 游戏工作室代理架构

通过 48 个协调运作的 Claude Code 子代理管理独立游戏开发。
每个代理都拥有特定领域，从而强制实现关注点分离与质量保障。

## 技术栈

- **Engine**: [选择：Godot 4 / Unity / Unreal Engine 5]
- **Language**: [选择：GDScript / C# / C++ / Blueprint]
- **Version Control**: 使用 Git 的 trunk-based development
- **Build System**: [选择引擎后指定]
- **Asset Pipeline**: [选择引擎后指定]

> **注意 / Note**：已为 Godot、Unity 和 Unreal 提供引擎专用代理，
> 并配有对应的细分专长子代理。请使用与你的引擎相匹配的那一组。

## 项目结构 / Project Structure

@.claude/docs/directory-structure.md

## 引擎版本参考 / Engine Version Reference

@docs/engine-reference/godot/VERSION.md

## 技术偏好 / Technical Preferences

@.claude/docs/technical-preferences.md

## 协调规则 / Coordination Rules

@.claude/docs/coordination-rules.md

## 协作协议 / Collaboration Protocol

**以用户驱动的协作为主，而非自主执行。**
每项任务都遵循：**Question -> Options -> Decision -> Draft -> Approval**

- 在使用 Write/Edit 工具之前，代理必须先询问 “May I write this to [filepath]?”
- 在请求批准之前，代理必须先展示草稿或摘要
- 多文件修改必须对完整改动集获得明确批准
- 未经用户指示不得提交 commit

完整协议与示例请参见 `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`。

> **首次会话？ / First session?** 如果项目尚未配置引擎且还没有游戏概念，
> 请运行 `/start` 以开始引导式初始化流程。

## 编码标准 / Coding Standards

@.claude/docs/coding-standards.md

## 上下文管理 / Context Management

@.claude/docs/context-management.md
