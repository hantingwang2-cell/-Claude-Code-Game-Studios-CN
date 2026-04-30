# Godot 动画 — 快速参考

最后验证：2026-02-12 | 引擎：Godot 4.6

## 相比 ~4.3 的变更（LLM 知识截止点）

### 4.6 变更
- **IK 系统已完全恢复**：为 3D 骨骼提供完整的逆向运动学
  - CCDIK、FABRIK、Jacobian IK、Spline IK、TwoBoneIK
  - 通过 `SkeletonModifier3D` 节点应用（不是旧版 IK 方案）
- **动画编辑器 QoL 改进**：Bezier 节点组支持 solo/hide/lock/delete；时间轴可拖拽

### 4.5 变更
- **BoneConstraint3D**：可通过 modifier 将骨骼绑定到其他骨骼
  - `AimModifier3D`、`CopyTransformModifier3D`、`ConvertTransformModifier3D`

### 4.3 变更（已包含在训练数据中）
- **AnimationMixer**：成为 AnimationPlayer 和 AnimationTree 的共同基类
  - `method_call_mode` → `callback_mode_method`
  - `playback_active` → `active`
  - `bone_pose_updated` 信号 → `skeleton_updated`
- **`Skeleton3D.add_bone()`**：现在返回 `int32`（此前为 `void`）

## 当前 API 模式

### AnimationPlayer（API 未变，更换了新的基类）
```gdscript
@onready var anim_player: AnimationPlayer = %AnimationPlayer

func play_attack() -> void:
    anim_player.play(&"attack")
    await anim_player.animation_finished
```

### IK 配置（4.6 — 新增）
```gdscript
# 将基于 SkeletonModifier3D 的 IK 节点作为 Skeleton3D 的子节点添加
# 可用类型：
# - SkeletonModifier3D（基类）
# - TwoBoneIK（手臂、腿部）
# - FABRIK（链条、触手）
# - CCDIK（尾巴、脊柱）
# - Jacobian IK（复杂多关节）
# - Spline IK（沿曲线）

# 可在编辑器或代码中配置：
# 1. 将 IK modifier 节点添加为 Skeleton3D 的子节点
# 2. 设置 target bone 和 tip bone
# 3. 添加一个 Marker3D 作为 IK 目标
# 4. IK 求解器会在每一帧自动运行
```

### BoneConstraint3D（4.5 — 新增）
```gdscript
# 添加为 Skeleton3D 的子节点
# 类型：
# - AimModifier3D：让骨骼朝向目标
# - CopyTransformModifier3D：镜像另一个骨骼的变换
# - ConvertTransformModifier3D：重映射变换值
```

### AnimationTree（基类在 4.3 中发生变化）
```gdscript
# AnimationTree 现在继承自 AnimationMixer（不再直接继承 Node）
# 使用 AnimationMixer 属性：
@onready var anim_tree: AnimationTree = %AnimationTree

func _ready() -> void:
    anim_tree.active = true  # 不是 playback_active（自 4.3 起已弃用）
```

## 常见错误
- 使用 `playback_active` 而不是 `active`（自 4.3 起已弃用）
- 使用 `bone_pose_updated` 信号而不是 `skeleton_updated`（在 4.3 中重命名）
- 使用旧版 IK 方案，而不是 SkeletonModifier3D 系统（在 4.6 中恢复）
- 对动画节点做类型检查时，没有检查 `is AnimationMixer`
