---
paths:
  - "assets/shaders/**"
---

# Shader 代码规范

`assets/shaders/` 中的所有 shader 文件必须遵循这些规范,以保持视觉质量、性能和跨平台兼容性。

## 命名约定
- 文件命名:`[type]_[category]_[name].[ext]`
  - `spatial_env_water.gdshader` (Godot)
  - `SG_Env_Water` (Unity Shader Graph)
  - `M_Env_Water` (Unreal Material)
- 使用能够表明材质用途的描述性名称
- 使用 shader 类型前缀:`spatial_`、`canvas_`、`particles_`、`post_`

## 代码质量
- 所有 uniform/参数必须具有描述性名称和适当的提示
- 对相关参数进行分组(Godot:`group_uniforms`,Unity:`[Header]`,Unreal:Category)
- 为不明显的计算添加注释(尤其是数学密集型部分)
- 不使用魔法数字 — 使用命名常量或文档化的 uniform 值
- 在每个 shader 文件顶部包含作者和用途注释

## 性能要求
- 为每个 shader 记录目标平台和复杂度预算
- 使用适当的精度:在移动平台上不需要完整精度时使用 `half`/`mediump`
- 在片段着色器中最小化纹理采样
- 避免在片段着色器中使用动态分支 — 使用 `step()`、`mix()`、`smoothstep()`
- 不在循环内读取纹理
- 模糊效果使用双通道方法(先水平后垂直)

## 跨平台
- 在最低规格目标硬件上测试 shader
- 为较低质量级别提供后备/简化版本
- 记录 shader 针对的渲染管线(Forward/Deferred、URP/HDRP、Forward+/Mobile/Compatibility)
- 不要在同一目录中混合来自不同渲染管线的 shader

## 变体管理
- 最小化 shader 变体 — 每个变体都是单独编译的 shader
- 记录所有关键字/变体及其用途
- 尽可能使用特性剥离来减小构建大小
- 记录并监控每个 shader 的总变体数量
