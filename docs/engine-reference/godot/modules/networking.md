# Godot Networking — 快速参考

最后校验：2026-02-12 | 引擎：Godot 4.6

## 相较于 ~4.3 的变化（LLM 知识截止点）

### 4.6 变更
- **breaking changes 中的 Networking 章节**：关于 4.5→4.6 层级的具体变更，请参阅官方迁移指南

### 4.5 变更
- **没有重大的 networking API 破坏性变更** —— 核心多人游戏 API 保持稳定

## 当前 API 模式

### 高层多人游戏
```gdscript
# Server
func host_game(port: int = 9999) -> void:
    var peer := ENetMultiplayerPeer.new()
    peer.create_server(port)
    multiplayer.multiplayer_peer = peer
    multiplayer.peer_connected.connect(_on_peer_connected)
    multiplayer.peer_disconnected.connect(_on_peer_disconnected)

# Client
func join_game(address: String, port: int = 9999) -> void:
    var peer := ENetMultiplayerPeer.new()
    peer.create_client(address, port)
    multiplayer.multiplayer_peer = peer
```

### RPC
```gdscript
# 服务器权威（server-authoritative）模式
@rpc("any_peer", "call_local", "reliable")
func request_action(action_data: Dictionary) -> void:
    if not multiplayer.is_server():
        return
    # 在服务器上校验，然后广播
    _execute_action.rpc(action_data)

@rpc("authority", "call_local", "reliable")
func _execute_action(action_data: Dictionary) -> void:
    # 所有 peer 执行已校验的动作
    pass
```

### MultiplayerSpawner 和 MultiplayerSynchronizer
```gdscript
# 使用 MultiplayerSpawner 进行节点自动复制
# 使用 MultiplayerSynchronizer 进行属性同步

# MultiplayerSynchronizer 配置：
# 1. 作为需要同步节点的子节点添加
# 2. 在编辑器中配置复制属性
# 3. 设置可见性过滤器以控制相关性
```

### SceneMultiplayer 配置
```gdscript
func _ready() -> void:
    var scene_mp := multiplayer as SceneMultiplayer
    scene_mp.auth_callback = _authenticate_peer
    scene_mp.server_relay = false  # 直接 peer 连接

func _authenticate_peer(id: int, data: PackedByteArray) -> void:
    # 自定义认证逻辑
    pass
```

## 常见错误
- 客户端到服务器的 RPC 没有使用 `"any_peer"`（默认只允许 authority）
- 在没有服务器端校验的情况下信任客户端数据
- 对游戏状态变更使用 `"unreliable"`（它只适合位置更新）
- 在已生成的节点上没有设置多人游戏 authority（`set_multiplayer_authority()`）
