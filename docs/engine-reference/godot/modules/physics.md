# Godot 物理系统 — 快速参考

最后验证：2026-02-12 | 引擎：Godot 4.6

## 自 ~4.3 以来的变化（LLM 知识截止点）

### 4.6 变化
- **Jolt Physics 已成为新项目的默认 3D 物理引擎**
  - 现有项目会保留当前的物理引擎设置
  - 相比 GodotPhysics3D，具有更好的确定性、稳定性和性能
  - 某些 HingeJoint3D 属性（`damp`）仅在 GodotPhysics3D 中有效
  - 2D 物理**没有变化**（仍然是 Godot Physics 2D）

### 4.5 变化
- **3D 物理插值架构重构**：从 RenderingServer 移到了 SceneTree
  - 面向用户的 API 没有变化，但在某些边界情况下，内部行为可能有所不同

## 物理引擎选择（4.6）

```text
Project Settings → Physics → 3D → Physics Engine:
- Jolt Physics（新项目默认）
- GodotPhysics3D（旧版，仍可用）
```

### Jolt 与 GodotPhysics3D 对比

| 特性 | Jolt（默认） | GodotPhysics3D |
|---------|---------------|----------------|
| 确定性 | 更好 | 不一致 |
| 稳定性 | 更好 | 足够 |
| 性能 | 在复杂场景中更好 | 足够 |
| HingeJoint3D `damp` | 不支持 | 支持 |
| 运行时警告 | 会对不支持的属性发出警告 | 不会 |
| 碰撞边距 | 行为可能不同 | 原始行为 |

## 当前 API 模式

### 基础物理设置（无变化）
```gdscript
# CharacterBody3D movement — API unchanged across engines
extends CharacterBody3D

@export var speed: float = 5.0
@export var jump_velocity: float = 4.5

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity += get_gravity() * delta

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    var input_dir: Vector2 = Input.get_vector("left", "right", "forward", "back")
    var direction: Vector3 = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
    velocity.x = direction.x * speed
    velocity.z = direction.z * speed

    move_and_slide()
```

### 射线检测（无变化）
```gdscript
var space_state: PhysicsDirectSpaceState3D = get_world_3d().direct_space_state
var query := PhysicsRayQueryParameters3D.create(from, to)
query.collision_mask = collision_mask
var result: Dictionary = space_state.intersect_ray(query)
if result:
    var hit_point: Vector3 = result.position
    var hit_normal: Vector3 = result.normal
```

## 常见错误
- 误以为 GodotPhysics3D 仍是默认选项（自 4.6 起默认是 Jolt）
- 使用 HingeJoint3D 的 `damp` 属性时未检查物理引擎（Jolt 会忽略它）
- 在切换物理引擎时，没有测试碰撞相关的边界情况
