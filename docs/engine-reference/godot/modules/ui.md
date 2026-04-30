# Godot UI — 快速参考

最后校验：2026-02-12 | 引擎：Godot 4.6

## 相比 ~4.3 的变化（LLM 知识截止版本）

### 4.6 变化
- **双焦点系统**：鼠标/触摸焦点现已与键盘/手柄焦点分离
  - 视觉反馈会根据输入方式不同而变化
  - 自定义焦点实现可能需要更新
- **TabContainer**：Tab 属性现在可直接在 Inspector 中编辑
- **TileMapLayer scene tile rotation**：场景 tile 现在可以像 atlas tile 一样旋转

### 4.5 变化
- **FoldableContainer**：新增手风琴式 UI 节点，用于可折叠区块
- **递归式 Control 行为**：可通过单个属性为整棵节点层级禁用鼠标/焦点
- **屏幕阅读器支持**：Control 节点可与 AccessKit 配合使用
- **实时翻译预览**：可在编辑器中测试不同语言区域
- **`RichTextLabel.push_meta`**：新增可选 `tooltip` 参数（从 4.4 引入）

### 4.4 变化
- **`GraphEdit.connect_node`**：新增可选 `keep_alive` 参数

## 当前 API 模式

### Theme 和 Style（4.6）
```gdscript
# Editor 默认使用新的 "Modern" 主题
# 对于游戏 UI，仍然像以前一样使用自定义主题：
var theme := Theme.new()
theme.set_color(&"font_color", &"Label", Color.WHITE)
theme.set_font_size(&"font_size", &"Label", 24)
```

### 焦点管理（4.6 — 已变更）
```gdscript
# 键盘/手柄焦点（grab_focus 仍然有效）
func _ready() -> void:
    %StartButton.grab_focus()

# 重要：在 4.6 中，鼠标悬停与键盘焦点是分开的
# 两者可同时作用于不同的控件
# 请同时使用鼠标和键盘/手柄测试你的 UI

# 焦点邻居（未变更）
%Button1.focus_neighbor_bottom = %Button2.get_path()
%Button1.focus_neighbor_right = %Button3.get_path()
```

### FoldableContainer（4.5 — 新增）
```gdscript
# 手风琴式可折叠容器
# 将其作为你想做成可折叠内容的父节点
# 点击标题时，子节点会显示/隐藏
# 可通过编辑器属性或代码配置
```

### 递归禁用（4.5 — 新增）
```gdscript
# 为整棵层级禁用所有鼠标/焦点交互
# 适合禁用整个菜单区块
%SettingsPanel.mouse_filter = Control.MOUSE_FILTER_IGNORE
# 在 4.5+ 中，这个设置可以递归传播到子节点
```

### 面向本地化的 UI（最佳实践）
```gdscript
# 所有可见字符串都使用 tr()
label.text = tr("MENU_START_GAME")

# 为 Label 启用自动换行（不同语言文本长度不同）
label.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART

# 使用编辑器中的实时翻译预览进行测试（4.5+）
```

## 常见错误
- 误以为 `grab_focus()` 会影响鼠标焦点（在 4.6 中它只作用于键盘/手柄）
- 升级到 4.6 后，没有同时用鼠标和手柄测试 UI
- 直接硬编码字符串，而不是使用 `tr()` 做本地化
- 可折叠 UI 没有使用 `FoldableContainer`（4.5 新增，比自定义实现更简洁）
