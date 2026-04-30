---
name: test-setup
description: "为项目引擎搭建测试框架和 CI/CD 流水线。创建 tests/ 目录结构、引擎特定的测试运行器配置以及 GitHub Actions 工作流。在第一个冲刺开始前的技术设置阶段运行一次。"
argument-hint: "[force]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, Write
---

# Test Setup 测试设置

本技能为项目搭建自动化测试基础设施。
它会检测已配置的引擎，生成相应的测试运行器配置，创建标准目录布局，并连接 CI/CD，使测试在每次推送时运行。

在技术设置阶段运行一次，在任何实现开始之前。在冲刺开始时安装测试框架需要 30 分钟。
在第四个冲刺时安装测试框架需要 3 个冲刺。

**输出：** `tests/` 目录结构 + `.github/workflows/tests.yml`

---

## 阶段 1：检测引擎和现有状态

1. **读取引擎配置**：
   - 读取 `.Codex/docs/technical-preferences.md` 并提取 `Engine:` 值。
   - 如果引擎未配置（`[TO BE CONFIGURED]`），停止：
     "引擎未配置。请先运行 `/setup-engine`，然后重新运行 `/test-setup`。"

2. **检查现有测试基础设施**：
   - Glob `tests/` — 目录是否存在？
   - Glob `tests/unit/` 和 `tests/integration/` — 子目录是否存在？
   - Glob `.github/workflows/` — CI 工作流文件是否存在？
   - Glob `tests/gdunit4_runner.gd`（Godot）或 `tests/EditMode/`（Unity）或
     `Source/Tests/`（Unreal）以查找引擎特定的构件。

3. **报告发现**：
   - "引擎：[engine]。测试目录：[已找到 / 未找到]。CI 工作流：[已找到 / 未找到]。"
   - 如果所有内容都已存在且未传递 `force` 参数：
     "测试基础设施似乎已就位。使用 `/test-setup force` 重新运行以重新生成。
     继续操作不会覆盖现有测试文件。"

如果传递了 `force` 参数，跳过"已存在"的提前退出并继续 — 但仍不覆盖给定路径上已存在的文件。
仅创建缺失的文件。

---

## 阶段 2：呈现计划

根据检测到的引擎和现有状态，呈现计划：

```
## 测试设置计划 — [Engine]

我将创建以下内容（跳过任何已存在的）：

tests/
  unit/           — 公式、状态和逻辑的隔离单元测试
  integration/    — 跨系统测试和保存/加载往返测试
  smoke/          — 关键路径测试列表（15 分钟手动门禁）
  evidence/       — 截图和手动测试签署记录
  README.md       — 测试框架文档

[引擎特定文件 — 见下方各引擎详情]

.github/workflows/tests.yml  — CI：在每次推送到 main 时运行测试

预计时间：创建所有文件约 5 分钟。
```

询问："我可以创建这些文件吗？我不会覆盖这些路径上已存在的任何测试文件。"

未经批准不得继续。

---

## 阶段 3：创建目录结构

获得批准后，创建以下文件：

### `tests/README.md`

```markdown
# 测试基础设施

**引擎**：[engine name + version]
**测试框架**：[GdUnit4 | Unity Test Framework | UE Automation]
**CI**：`.github/workflows/tests.yml`
**设置日期**：[date]

## 目录布局

```
tests/
  unit/           # 隔离单元测试（公式、状态机、逻辑）
  integration/    # 跨系统和保存/加载测试
  smoke/          # /smoke-check 门禁的关键路径测试列表
  evidence/       # 截图日志和手动测试签署记录
```

## 运行测试

[引擎特定命令 — 见下方]

## 测试命名

- **文件**：`[system]_[feature]_test.[ext]`
- **函数**：`test_[scenario]_[expected]`
- **示例**：`combat_damage_test.gd` → `test_base_attack_returns_expected_damage()`

## 故事类型 → 测试证据

| 故事类型 | 所需证据 | 位置 |
|---|---|---|
| Logic | 自动化单元测试 — 必须通过 | `tests/unit/[system]/` |
| Integration | 集成测试或游戏测试文档 | `tests/integration/[system]/` |
| Visual/Feel | 截图 + 负责人签署 | `tests/evidence/` |
| UI | 手动演练或交互测试 | `tests/evidence/` |
| Config/Data | 冒烟测试通过 | `production/qa/smoke-*.md` |

## CI

测试在每次推送到 `main` 和每个拉取请求时自动运行。
测试套件失败会阻止合并。
```
```

### 引擎特定文件

#### Godot 4（`Engine: Godot`）

创建 `tests/gdunit4_runner.gd`：

```gdscript
# GdUnit4 测试运行器 — 由 CI 和 /smoke-check 调用
# 用法：godot --headless --script tests/gdunit4_runner.gd
extends SceneTree

func _init() -> void:
    var runner := load("res://addons/gdunit4/GdUnitRunner.gd")
    if runner == null:
        push_error("未找到 GdUnit4。通过 AssetLib 或 addons/ 安装。")
        quit(1)
        return
    var instance = runner.new()
    instance.run_tests()
    quit(0)
```

创建 `tests/unit/.gdignore_placeholder`，内容为：
`# 单元测试放在这里 — 每个系统一个子目录（例如 tests/unit/combat/）`

创建 `tests/integration/.gdignore_placeholder`，内容为：
`# 集成测试放在这里 — 每个系统一个子目录`

在 README 中注明：**安装 GdUnit4**
```
1. 打开 Godot → AssetLib → 搜索 "GdUnit4" → 下载并安装
2. 启用插件：项目 → 项目设置 → 插件 → GdUnit4 ✓
3. 重启编辑器
4. 验证：res://addons/gdunit4/ 存在
```

#### Unity（`Engine: Unity`）

创建 `tests/EditMode/` 占位文件 `tests/EditMode/README.md`：
```markdown
# Edit Mode 测试
在不进入 Play Mode 的情况下运行的单元测试。
用于纯逻辑：公式、状态机、数据验证。
需要程序集定义：`tests/EditMode/EditModeTests.asmdef`
```

创建 `tests/PlayMode/README.md`：
```markdown
# Play Mode 测试
在真实游戏场景中运行的集成测试。
用于跨系统交互、物理和协程。
需要程序集定义：`tests/PlayMode/PlayModeTests.asmdef`
```

在 README 中注明：**启用 Unity Test Framework**
```
窗口 → 通用 → Test Runner
（Unity Test Framework 在 Unity 2019+ 中默认包含）
```

#### Unreal Engine（`Engine: Unreal` 或 `Engine: UE5`）

创建 `Source/Tests/README.md`：
```markdown
# Unreal 自动化测试
测试使用 UE 自动化测试框架。
运行方式：Session Frontend → Automation → 选择 "MyGame." 测试
或无头运行：UnrealEditor -nullrhi -ExecCmds="Automation RunTests MyGame.; Quit"

测试类命名：F[SystemName]Test
测试类别命名："MyGame.[System].[Feature]"
```

---

## 阶段 4：创建 CI/CD 工作流

### Godot 4

创建 `.github/workflows/tests.yml`：

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run GdUnit4 Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          lfs: true

      - name: Run GdUnit4 Tests
        uses: MikeSchulze/gdUnit4-action@v1
        with:
          godot-version: '[VERSION FROM docs/engine-reference/godot/VERSION.md]'
          paths: |
            tests/unit
            tests/integration
          report-name: test-results

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: reports/
```

### Unity

创建 `.github/workflows/tests.yml`：

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run Unity Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          lfs: true

      - name: Run Edit Mode Tests
        uses: game-ci/unity-test-runner@v4
        env:
          UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
        with:
          testMode: editmode
          artifactsPath: test-results/editmode

      - name: Run Play Mode Tests
        uses: game-ci/unity-test-runner@v4
        env:
          UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
        with:
          testMode: playmode
          artifactsPath: test-results/playmode

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results/
```

注意：Unity CI 需要 `UNITY_LICENSE` 密钥。在首次 CI 运行前添加到 GitHub 仓库密钥中。

### Unreal Engine

创建 `.github/workflows/tests.yml`：

```yaml
name: Automated Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run UE Automation Tests
    runs-on: self-hosted  # UE 需要安装了编辑器的本地运行器

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          lfs: true

      - name: Run Automation Tests
        run: |
          "$UE_EDITOR_PATH" "${{ github.workspace }}/[ProjectName].uproject" \
            -nullrhi -nosound \
            -ExecCmds="Automation RunTests MyGame.; Quit" \
            -log -unattended
        shell: bash

      - name: Upload Logs
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-logs
          path: Saved/Logs/
```

注意：UE CI 需要安装了 Unreal Editor 的自托管运行器。
在运行器上设置 `UE_EDITOR_PATH` 环境变量。

---

## 阶段 5：创建冒烟测试种子

创建 `tests/smoke/critical-paths.md`：

```markdown
# 冒烟测试：关键路径

**目的**：在任何 QA 交接前在 15 分钟内运行这 10-15 项检查。
**运行方式**：`/smoke-check`（读取此文件）
**更新**：在实现新核心系统时添加新条目。

## 核心稳定性（始终运行）

1. 游戏启动到主菜单无崩溃
2. 可以从主菜单开始新游戏/会话
3. 主菜单响应所有输入无冻结

## 核心机制（每个冲刺更新）

<!-- 在此处添加每个冲刺实现的主要机制 -->
<!-- 示例："玩家可以移动、跳跃，相机正确跟随" -->
4. [主要机制 — 在实现第一个核心系统时更新]

## 数据完整性

5. 保存游戏完成无错误（一旦实现保存系统）
6. 加载游戏恢复正确状态（一旦实现加载系统）

## 性能

7. 目标硬件上无可见帧率下降（60fps 目标）
8. 5 分钟游戏过程中无内存增长（一旦实现核心循环）
```

---

## 阶段 6：设置后总结

写入所有文件后，报告：

```
已为 [engine] 创建测试基础设施。

已创建文件：
- tests/README.md
- tests/unit/（目录）
- tests/integration/（目录）
- tests/smoke/critical-paths.md
- tests/evidence/（目录）
[引擎特定文件]
- .github/workflows/tests.yml

后续步骤：
1. [引擎特定安装步骤，例如"通过 AssetLib 安装 GdUnit4"]
2. 编写您的第一个测试：创建 tests/unit/[first-system]/[system]_test.[ext]
3. 在第一个冲刺前运行 `/qa-plan sprint` 以分类故事并设置测试证据要求
4. 在每次 QA 交接前运行 `/smoke-check`

门禁说明：/gate-check Technical Setup → Pre-Production 现在要求：
- tests/ 目录包含 unit/ 和 integration/ 子目录
- .github/workflows/tests.yml
- 至少一个示例测试文件
在推进前运行 /test-setup 并编写一个示例测试。

结论：**完成** — 测试框架已搭建，CI/CD 已连接。
```

---

## 协作协议

- **永远不要覆盖现有测试文件** — 仅创建缺失的文件。
  如果测试运行器文件存在，保持原样。
- **创建文件前始终询问** — 阶段 2 需要明确批准。
- **引擎检测不可协商** — 如果引擎未配置，停止并重定向到 `/setup-engine`。不要猜测。
- **`force` 标志跳过"已存在"的提前退出，但永不覆盖。**
  它意味着"即使目录已存在也创建任何缺失的文件。"
- 对于 Unity CI，请注意必须手动配置 `UNITY_LICENSE` 密钥。不要尝试自动化许可证管理。
