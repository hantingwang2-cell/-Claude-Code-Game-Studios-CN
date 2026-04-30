---
name: asset-audit
description: "审计游戏资产是否符合命名规范、文件大小预算、格式标准和流水线要求。识别孤立资产、缺失引用和标准违规项。"
argument-hint: "[category|all]"
user-invocable: true
allowed-tools: Read, Glob, Grep
# Read-only diagnostic skill — no specialist agent delegation needed
---

## Phase 1: 读取标准

读取 art bible 或相关设计文档中的资产标准，以及 AGENTS.md 中的命名规范。

---

## Phase 2: 扫描资产目录

使用 Glob 扫描目标资产目录：

- `assets/art/**/*` 用于美术资产
- `assets/audio/**/*` 用于音频资产
- `assets/vfx/**/*` 用于 VFX 资产
- `assets/shaders/**/*` 用于 shader
- `assets/data/**/*` 用于数据文件

---

## Phase 3: 执行合规检查

**命名规范：**
- 美术：`[category]_[name]_[variant]_[size].[ext]`
- 音频：`[category]_[context]_[name]_[variant].[ext]`
- 所有文件都必须为小写并使用下划线

**文件标准：**
- 贴图：尺寸为 2 的幂、格式正确（UI 用 PNG、3D 用压缩格式）、且在大小预算内
- 音频：采样率正确、格式正确（SFX 用 OGG，音乐用 OGG/MP3）、且时长不超限
- 数据：JSON/YAML 有效，并符合 schema

**孤立资产：** 搜索代码中对每个资产文件的引用。标记没有任何引用的资产。

**缺失资产：** 搜索代码中的资产引用，并验证对应文件是否存在。

---

## Phase 4: 输出审计报告

```markdown
# Asset Audit Report -- [Category] -- [Date]

## Summary
- **Total assets scanned**: [N]
- **Naming violations**: [N]
- **Size violations**: [N]
- **Format violations**: [N]
- **Orphaned assets**: [N]
- **Missing assets**: [N]
- **Overall health**: [CLEAN / MINOR ISSUES / NEEDS ATTENTION]

## Naming Violations
| File | Expected Pattern | Issue |
|------|-----------------|-------|

## Size Violations
| File | Budget | Actual | Overage |
|------|--------|--------|---------|

## Format Violations
| File | Expected Format | Actual Format |
|------|----------------|---------------|

## Orphaned Assets (no code references found)
| File | Last Modified | Size | Recommendation |
|------|-------------|------|---------------|

## Missing Assets (referenced but not found)
| Reference Location | Expected Path |
|-------------------|---------------|

## Recommendations
[Prioritized list of fixes]

## Verdict: [COMPLIANT / WARNINGS / NON-COMPLIANT]
```

此技能是只读的——它会产出报告，但不会写入文件。

---

## Phase 5: 后续步骤

- 使用 AGENTS.md 中定义的模式修复命名违规项。
- 在人工确认后删除已确认的孤立资产。
- 运行 `/content-audit`，将资产数量与 GDD 中规定的需求进行交叉检查。
