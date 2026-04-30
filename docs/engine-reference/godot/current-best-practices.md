# Godot — 当前最佳实践

最后校验：2026-02-12 | 引擎：Godot 4.6

以下实践是相较于模型训练数据（约 4.3）**新增或已变更**的内容。
本文用于补充代理的内置知识，而非替代。

## GDScript (4.5+)

- **可变参数 (Variadic arguments)**：函数现在可以接受任意数量的参数
  ```gdscript
  func log_values(prefix: String, values: Variant...) -> void:
      for v in values:
          print(prefix, ": ", v)
  ```

- **抽象类与抽象方法**：使用 `@abstract` 强制继承方实现
  ```gdscript
  @abstract
  class_name BaseEnemy extends CharacterBody3D

  @abstract
  func get_attack_pattern() -> Array[Attack]:
      pass  # 子类必须覆写
  ```

- **脚本回溯 (Script backtracing)**：即使在 Release 构建中也可获得详细调用栈

## 物理 (4.6)

- **Jolt Physics 成为新项目默认的 3D 物理引擎**
  - 相比 GodotPhysics3D，具有更好的确定性与稳定性
  - 某些 HingeJoint3D 属性（如 `damp`）仅在 GodotPhysics 下生效
  - 切换路径：Project Settings → Physics → 3D → Physics Engine
  - 2D 物理无变化（仍为 Godot Physics 2D）

## 渲染 (4.6)

- **D3D12 成为 Windows 默认后端**（此前为 Vulkan）—— 以获得更好的驱动兼容性
- **Glow 现在会在 tonemapping 之前处理**，并采用 screen blending mode —— 现有 glow 配置的视觉效果可能会发生变化
- **SSR 已重构** —— 在真实感、稳定性和性能上都有显著提升
- **AgX tonemapper** —— 新增白点与对比度控制

## 渲染 (4.5)

- **Shader Baker**：可预编译着色器，消除启动时的卡顿
- **SMAA 1x**：新增抗锯齿选项 —— 比 FXAA 更清晰，比 TAA 更省性能
- **Stencil buffer**：可用于高级遮罩 / 传送门效果
- **Bent normal maps**：在法线贴图纹理中提供方向性遮蔽
- **Specular occlusion**：环境光遮蔽现在会影响反射效果

## 无障碍 (4.5+)

- **屏幕阅读器支持**：Control 节点可通过 AccessKit 与无障碍工具集成
- **实时翻译预览**：可直接在编辑器中测试不同语言下的 GUI 布局
- **FoldableContainer**：新增手风琴式 UI 节点，用于可折叠分区
- **递归禁用 Control**：通过单个属性即可禁用整棵节点层级的鼠标 / 焦点交互

## 动画 (4.5+)

- **BoneConstraint3D**：可通过 modifier 将骨骼绑定到其他骨骼
  - AimModifier3D, CopyTransformModifier3D, ConvertTransformModifier3D

## 动画 (4.6)

- **IK 系统已完全恢复**：3D 完整逆向运动学重新回归
  - 可用 modifier：CCDIK, FABRIK, Jacobian IK, Spline IK, TwoBoneIK
  - 通过 `SkeletonModifier3D` 节点应用

## 资源 (4.5+)

- **`duplicate_deep()`**：为嵌套资源树提供显式深拷贝
  - 旧的 `duplicate()` 行为仍保留，以保持向后兼容
  - 当你需要为每个实例复制嵌套资源时，应使用 `duplicate_deep()`

## 导航 (4.5+)

- **专用 2D 导航服务器**：不再通过 3D NavigationServer 代理
  - 可减小纯 2D 游戏的导出二进制体积

## UI (4.6)

- **双焦点系统**：鼠标 / 触摸焦点现已与键盘 / 手柄焦点分离
  - 不同输入方式下的视觉反馈会有所不同
  - 设计自定义焦点行为时需要考虑这一点

## 编辑器工作流 (4.6)

- 更灵活的 dock 拖放，带蓝色轮廓预览（包括底部面板）
- 大多数面板支持浮动窗口（Debugger 除外）
- 新增快捷键：Alt+O（Output）、Alt+S（Shader）
- 导出变量自动生成：可将资源从 FileSystem 拖入脚本编辑器
- 在启用 “Live Preview” 后，Quick Open 对话框支持实时预览
- 新增 “Select Mode”（v 键）以防止误操作变换；原模式更名为 “Transform Mode”（q 键）

## 平台 (4.5+)

- **visionOS 导出**：自开源以来首个新增平台（窗口化应用模式）
- **SDL3 gamepad driver**：提供更好的跨平台手柄支持
- **Android**：支持 edge-to-edge display、camera feed access、16KB page support（Android 15+）
- **Linux**：Wayland 子窗口支持，多窗口能力更完善
