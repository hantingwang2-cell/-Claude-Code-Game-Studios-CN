# Godot 渲染 — 快速参考

最后验证时间：2026-02-12 | 引擎：Godot 4.6

## 相较于约 4.3 的变更（LLM 知识截止点）

### 4.6 变更
- **D3D12 已成为 Windows 上的默认渲染后端**（此前为 Vulkan）
- **Glow 现在会在 tonemapping 之前处理**（此前在之后）—— 使用 screen blending 模式
- **AgX tonemapper**：新增白点与对比度控制
- **SSR 已重构**：真实感、画面稳定性和性能都有提升

### 4.5 变更
- **Shader Baker**：可预编译 shader，以缩短启动时间
- **SMAA 1x**：新的抗锯齿选项（比 FXAA 更锐利，比 TAA 开销更低）
- **Stencil buffer support**：支持选择性几何体遮罩 / 传送门效果
- **Bent normal maps**：在 normal map 纹理中编码方向性遮蔽信息
- **Specular occlusion**：环境光遮蔽现在会正确影响反射

### 4.4 变更
- **`RenderingDevice.draw_list_begin`**：移除了大量参数；新增可选的 `breadcrumb`
- **Shader texture types**：从 `Texture2D` 改为 `Texture` 基类类型
- **Particles `.restart()`**：新增可选的 `keep_seed` 参数

### 4.3 变更（已包含在训练数据中）
- **Compositor 节点**：`Compositor` + `CompositorEffect` 用于后处理链（post-processing chains）

## 当前 API 模式

### 后处理（4.3+）
```gdscript
# 使用 Compositor 节点——不要手动搭建 viewport shader chain
# 将 Compositor 作为 WorldEnvironment 或 Camera3D 的子节点
# 为每个后处理步骤创建 CompositorEffect 资源
```

### 抗锯齿选项（4.6）
```
Project Settings → Rendering → Anti Aliasing:
- MSAA 2D/3D: 硬件 MSAA（质量高，但开销大）
- Screen Space AA: FXAA（快，但模糊）或 SMAA（锐利，成本适中）  # SMAA 于 4.5 新增
- TAA: 时域抗锯齿（质量最好，但高速运动时会出现拖影）
```

### 渲染后端选择（4.6）
```
Project Settings → Rendering → Renderer:
- Forward+（默认）：功能完整，面向桌面平台
- Mobile：为移动端 / 低端设备优化，功能较少
- Compatibility：OpenGL 3.3 / WebGL 2，硬件兼容性最广

Windows 默认后端：D3D12（4.6 之前为 Vulkan）
```

## 常见错误
- 误以为 Vulkan 仍是 Windows 上的默认后端（自 4.6 起为 D3D12）
- 后处理仍使用手动 viewport chain，而不是 Compositor
- 在 shader uniform 类型中继续使用 `Texture2D`（自 4.4 起应使用 `Texture`）
- 项目存在大量 shader variant 时却没有使用 Shader Baker
