# Godot — 已弃用 API

最后验证时间：2026-02-12

如果某个代理建议使用“Deprecated”列中的任何 API，**必须**将其替换为“Use Instead”列中的对应项。

## 节点与类

| Deprecated | Use Instead | Since | Notes |
|------------|-------------|-------|-------|
| `TileMap` | `TileMapLayer` | 4.3 | 每一层使用一个独立节点，而不是使用多层节点 |
| `VisibilityNotifier2D` | `VisibleOnScreenNotifier2D` | 4.0 | 为了提高清晰度而重命名 |
| `VisibilityNotifier3D` | `VisibleOnScreenNotifier3D` | 4.0 | 为了提高清晰度而重命名 |
| `YSort` | `Node2D.y_sort_enabled` | 4.0 | 现在是 `Node2D` 上的属性，不再是独立节点 |
| `Navigation2D` / `Navigation3D` | `NavigationServer2D` / `NavigationServer3D` | 4.0 | 基于 Server 的 API |
| `EditorSceneFormatImporterFBX` | `EditorSceneFormatImporterFBX2GLTF` | 4.3 | 已重命名 |

## 方法与属性

| Deprecated | Use Instead | Since | Notes |
|------------|-------------|-------|-------|
| `yield()` | `await signal` | 4.0 | GDScript 2.0 协程语法 |
| `connect("signal", obj, "method")` | `signal.connect(callable)` | 4.0 | 基于 Callable 的连接方式 |
| `instance()` | `instantiate()` | 4.0 | 已重命名 |
| `PackedScene.instance()` | `PackedScene.instantiate()` | 4.0 | 已重命名 |
| `get_world()` | `get_world_3d()` | 4.0 | 明确区分 2D / 3D |
| `OS.get_ticks_msec()` | `Time.get_ticks_msec()` | 4.0 | 优先使用 `Time` 单例 |
| 用于嵌套资源的 `duplicate()` | `duplicate_deep()` | 4.5 | 可显式控制深拷贝 |
| `Skeleton3D` 信号 `bone_pose_updated` | `skeleton_updated` | 4.3 | 已重命名 |
| `AnimationPlayer.method_call_mode` | `AnimationMixer.callback_mode_method` | 4.3 | 已移动到基类 |
| `AnimationPlayer.playback_active` | `AnimationMixer.active` | 4.3 | 已移动到基类 |

## 模式（不只是 API）

| Deprecated Pattern | Use Instead | Why |
|--------------------|-------------|-----|
| 基于字符串的 `connect()` | 类型化信号连接 | 类型安全，且更方便重构 |
| 在 `_process()` 中使用 `$NodePath` | 使用 `@onready var` 缓存引用 | 性能更好：避免每帧都进行路径查找 |
| 未类型化的 `Array` / `Dictionary` | `Array[Type]`、类型化变量 | 利于 GDScript 编译器优化 |
| 在 shader 参数中使用 `Texture2D` | `Texture` 基类 | 在 4.4 中已变更 |
| 手动搭建后处理 viewport 链 | `Compositor` + `CompositorEffect` | 结构化后处理方案（4.3+） |
| 新项目继续使用 GodotPhysics3D | Jolt Physics 3D | 自 4.6 起为默认方案；稳定性更好 |
