# Godot 输入系统 — 快速参考

最后验证时间：2026-02-12 | 引擎：Godot 4.6

## 自约 4.3 以来的变化（LLM 知识截止点）

### 4.6 变更
- **双焦点系统**：鼠标/触摸焦点现已与键盘/手柄焦点分离
  - 视觉反馈会根据输入方式不同而变化
  - 自定义焦点实现可能需要更新
- **Select Mode 键位已变更**：`Select Mode` 现在是 `v` 键；旧模式重命名为 `Transform Mode`（`q` 键）

### 4.5 变更
- **SDL3 gamepad driver**：手柄处理已委托给 SDL 库，以获得更好的跨平台支持
- **Recursive Control disable**：单个属性即可为整棵节点层级禁用鼠标/焦点

### 4.3 变更（已包含在训练数据中）
- **InputEventShortcut**：用于菜单快捷键的专用事件类型（可选）

## 当前 API 模式

### Input Actions（无变化）
```gdscript
func _physics_process(delta: float) -> void:
    var input_dir: Vector2 = Input.get_vector(
        &"move_left", &"move_right", &"move_forward", &"move_back"
    )
    if Input.is_action_just_pressed(&"jump"):
        jump()
```

### Input Events（无变化）
```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton:
        if event.button_index == MOUSE_BUTTON_LEFT and event.pressed:
            handle_click(event.position)
    elif event is InputEventKey:
        if event.keycode == KEY_ESCAPE and event.pressed:
            toggle_pause()
```

### 焦点管理（4.6 — 已变更）
```gdscript
# 鼠标/触摸焦点与键盘/手柄焦点现在是分离的
# 视觉样式可能会根据当前激活的输入方式而不同
# 如果你有自定义焦点绘制，请同时测试两种输入方式

# 标准做法仍然可用：
func _ready() -> void:
    %StartButton.grab_focus()  # 键盘/手柄焦点

# 但要注意：在 4.6 中，鼠标悬停焦点 != 键盘焦点
```

### 手柄（4.5+ — SDL3 backend）
```gdscript
# API 无变化，但 SDL3 带来了：
# - 更好的跨平台设备检测
# - 改进的震动支持
# - 更一致的按键映射

func _input(event: InputEvent) -> void:
    if event is InputEventJoypadButton:
        if event.button_index == JOY_BUTTON_A and event.pressed:
            confirm_selection()
```

## 常见错误
- 没有同时测试鼠标与键盘两套焦点路径（4.6 的双焦点）
- 误以为 `grab_focus()` 会影响鼠标焦点（在 4.6 中它只影响键盘/手柄焦点）
- 在热路径中对 action 名称使用字符串字面量，而不是 `StringName`（`&"action"`）
