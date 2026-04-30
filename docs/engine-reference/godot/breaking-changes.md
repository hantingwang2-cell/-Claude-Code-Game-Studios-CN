# Godot — 破坏性变更

最后验证时间：2026-02-12

Godot 各版本之间的变更，重点关注超出 LLM 知识截止时间之后的变更（4.4+）。

## 4.5 → 4.6（2026 年 1 月 — 超出知识截止时间，风险高）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| 物理 | Jolt 现在是默认的 3D 物理引擎 | 新项目会自动使用 Jolt。现有项目会保留原有设置。某些 HingeJoint3D 属性（如 `damp`）仅在 GodotPhysics 下生效。 |
| 渲染 | Glow 在 tonemapping 之前处理 | 之前是在 tonemapping 之后。带有 glow 的场景视觉效果会发生变化。请在 WorldEnvironment 中调整 intensity/blend。 |
| 渲染 | Windows 上默认使用 D3D12 | 之前默认是 Vulkan。此更改是为了获得更好的驱动兼容性。 |
| 渲染 | AgX tonemapper 新增控制项 | 新增 white point 和 contrast 参数。 |
| 核心 | Quaternion 默认初始化为 identity | 之前为 zero。大多数代码通常不会受影响，但从严格意义上说这是破坏性变更。 |
| UI | 双焦点系统 | 鼠标/触摸焦点现已与键盘/手柄焦点分离。不同输入方式下的视觉反馈会有所不同。 |
| 动画 | IK 系统已完全恢复 | 通过 SkeletonModifier3D 节点支持 CCDIK、FABRIK、Jacobian IK、Spline IK、TwoBoneIK。 |
| 编辑器 | 默认启用新的 “Modern” 主题 | 灰度主题替代了原来的蓝色色调。恢复方式：Editor Settings → Interface → Theme → Style: Classic |
| 编辑器 | “Select Mode” 快捷键变更 | 新的 “Select Mode”（v 键）可防止误操作变换。旧模式更名为 “Transform Mode”（q 键）。 |
| 2D | TileMapLayer 的场景瓦片可旋转 | 场景瓦片现在可以像 atlas 瓦片一样旋转。 |
| 本地化 | CSV 支持复数形式 | 复数处理不再依赖 Gettext。并新增 context 列。 |
| C# | 自动提取字符串 | 翻译字符串现在会从 C# 代码中自动提取。 |
| 插件 | 新增 EditorDock 类 | 为插件停靠面板提供带布局控制的专用容器。 |

## 4.4 → 4.5（2025 年末 — 超出知识截止时间，风险高）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| GDScript | 新增可变参数 | 函数现在可通过 `...` 接收任意数量的参数——这是新的语言特性 |
| GDScript | `@abstract` 装饰器 | 现在可以强制约束抽象类和抽象方法 |
| GDScript | 脚本回溯 | 即使在 Release 构建中，也可获得详细调用栈 |
| 渲染 | 支持模板缓冲区 | 为高级视觉效果提供了新能力 |
| 渲染 | SMAA 1x 抗锯齿 | 新的后处理抗锯齿选项 |
| 渲染 | Shader Baker | 预编译着色器——据称在某些演示中可使启动速度提升 20 倍 |
| 渲染 | 弯曲法线贴图与镜面遮蔽 | 新增材质特性 |
| 无障碍 | 屏幕阅读器支持 | Control 节点可通过 AccessKit 与无障碍工具协同工作 |
| 编辑器 | 实时翻译预览 | 可在编辑器中测试不同语言下的 GUI 布局 |
| 物理 | 3D 插值架构重构 | 从 RenderingServer 移至 SceneTree。API 不变，但内部实现不同。 |
| 动画 | BoneConstraint3D | 新增：AimModifier3D、CopyTransformModifier3D、ConvertTransformModifier3D |
| 资源 | 新增 `duplicate_deep()` | 提供用于深度复制嵌套资源的显式新方法 |
| 导航 | 专用的 2D 导航服务器 | 不再作为 3D 导航的代理；对 2D 游戏可导出更小体积 |
| UI | FoldableContainer 节点 | 新增类似手风琴的容器，用于可折叠 UI 区块 |
| UI | 递归 Control 行为 | 可跨整个节点层级禁用鼠标/焦点交互 |
| 平台 | 支持导出到 visionOS | 新增平台目标 |
| 平台 | SDL3 gamepad driver | 将手柄处理委托给 SDL 库 |
| 平台 | 支持 Android 16KB page | 面向 Android 15+ 的 Google Play 发布已要求支持该特性 |

## 4.3 → 4.4（2025 年中 — 接近知识截止时间，需核实）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| 核心 | `FileAccess.store_*` 返回 `bool` | 之前为 `void`。涉及方法：`store_8`、`store_16`、`store_32`、`store_64`、`store_buffer`、`store_csv_line`、`store_double`、`store_float`、`store_half`、`store_line`、`store_pascal_string`、`store_real`、`store_string`、`store_var` |
| 核心 | `OS.execute_with_pipe` | 新增可选参数 `blocking` |
| 核心 | `RegEx.compile/create_from_string` | 新增可选参数 `show_error` |
| 渲染 | `RenderingDevice.draw_list_begin` | 移除了许多参数；新增 `breadcrumb` 参数 |
| 渲染 | 着色器纹理类型 | 参数/返回类型已从 `Texture2D` 改为 `Texture` |
| 粒子 | `.restart()` 方法 | 新增可选参数 `keep_seed`（适用于 CPU/GPU 2D/3D） |
| GUI | `RichTextLabel.push_meta` | 新增可选参数 `tooltip` |
| GUI | `GraphEdit.connect_node` | 新增可选参数 `keep_alive` |

## 4.2 → 4.3（已包含在训练数据中 — 风险低）

| 子系统 | 变更 | 详情 |
|-----------|--------|---------|
| 动画 | `Skeleton3D.add_bone` 返回 `int32` | 之前为 `void` |
| 动画 | `bone_pose_updated` 信号 | 已被 `skeleton_updated` 替代 |
| TileMap | `TileMapLayer` 取代 `TileMap` | 改为每层一个节点，而非单节点多层 |
| 导航 | `NavigationRegion2D` | 移除了 `avoidance_layers`、`constrain_avoidance` 属性 |
| 编辑器 | `EditorSceneFormatImporterFBX` | 已重命名为 `EditorSceneFormatImporterFBX2GLTF` |
| 动画 | AnimationMixer 基类 | AnimationPlayer 和 AnimationTree 现在都继承自 AnimationMixer |
