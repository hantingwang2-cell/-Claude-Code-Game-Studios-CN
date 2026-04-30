---
paths:
  - "tests/**"
---

# 测试标准 (Test Standards)

- 测试命名：`test_[system]_[scenario]_[expected_result]` 模式
- 每个测试必须具有清晰的 arrange/act/assert 结构
- 单元测试不得依赖外部状态（filesystem、network、database）
- 集成测试必须在执行后清理自身状态
- 性能测试必须指定可接受的阈值，超出时失败
- 测试数据必须在测试中定义或在专用 fixtures 中定义，绝不使用共享可变状态
- Mock 外部依赖 —— 测试应当快速且确定性
- 每个 bug 修复必须有一个回归测试，该测试应能捕获原始 bug

## 示例 (Examples)

**正确示例**（恰当的命名 + Arrange/Act/Assert）：

```gdscript
func test_health_system_take_damage_reduces_health() -> void:
    # Arrange
    var health := HealthComponent.new()
    health.max_health = 100
    health.current_health = 100

    # Act
    health.take_damage(25)

    # Assert
    assert_eq(health.current_health, 75)
```

**错误示例**：

```gdscript
func test1() -> void:  # 违规：无描述性名称
    var h := HealthComponent.new()
    h.take_damage(25)  # 违规：无 arrange 步骤，无清晰 assert
    assert_true(h.current_health < 100)  # 违规：不精确的断言
```
