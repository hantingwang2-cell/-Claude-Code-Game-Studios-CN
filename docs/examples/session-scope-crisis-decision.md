# 示例会话：范围危机（Scope Crisis）——战略决策制定

**背景：** 独立游戏个人开发者，项目进行到第 8 周（第 2 个月），即将接近 Alpha 里程碑。

**危机：**
- Alpha 里程碑还有 2 周
- Crafting system（制作系统，支柱 2）尚未实现
- lead programmer 表示完整实现 crafting 需要 3 周
- 投资人演示安排在 Alpha 阶段，必须展示所有支柱

**会话时长：** 约 25 分钟
**轮次：** 8
**结果：** 做出战略性范围决策，并形成文档化 ADR

---

## 第 1 轮：用户将问题升级给 creative-director

**User:**
> We have a problem. Alpha is in 2 weeks. The crafting system (Pillar 2 "Emergent Discovery") isn't implemented yet. Lead programmer says it'll take 3 weeks to implement fully. But the investor demo is at Alpha and they need to see both pillars (Combat + Crafting). What should I do?

## 第 2 轮：creative-director 收集完整背景

**Agent (creative-director):**
> 这是一个典型的“支柱 vs. 排期”冲突——也正是我应该帮助解决的问题。在给出建议方案之前，我先把完整背景梳理清楚。
>
> 首先，我来查看相关文档：
> - `production/milestones/alpha.md`（里程碑定义）
> - `design/pillars.md`（哪些内容不可妥协）
> - `design/gdd/crafting-system.md`（原始设计方案）
> - `production/sprints/sprint-current.md`（当前工作内容）
>
> [Reads documents]
>
> **已理解的背景：**
> - 支柱 2："通过实验实现涌现式发现（Emergent Discovery Through Experimentation）"（crafting 是其主要体现）
> - Alpha 成功标准："所有支柱都必须以可玩形式得到展示"
> - 投资人演示目的：验证项目愿景，并争取下一轮资金
> - 当前 crafting 设计：基于 tag 的推导系统，包含 12 个 tag、约 50 个 recipes，以及渐进式提示解锁
>
> **澄清问题：**
> 1. Alpha 日期是**硬性**的（投资人不会改期），还是**弹性**的（我们可以争取再延后 1 周）？
> 2. 仍然能体现支柱 2 的**最低限度 crafting** 是什么？（1 个 recipe？10 个 recipe？完整 tag system？）
> 3. 如果 Alpha 完全砍掉 crafting，会有哪里**出问题**？（游戏本身还说得通吗？）
> 4. 这段投资人关系有多**关键**？（有更好，没有也行的融资，还是决定项目生死？）
> 5. 当前**团队状态**如何？（已经被赶工拖垮，还是状态还行，必要时还能冲一把？）

## 第 3 轮：用户提供决策背景

**User:**
> 1. Hard date - investor flying in specifically for demo, can't reschedule
> 2. I think minimum is: discovery mechanic working (tag system) + 10 recipes. Doesn't need polish.
> 3. Without crafting, Alpha only shows combat. That's 50% of the vision - investor might think it's just another combat game
> 4. Make-or-break. This investor is our only lead. No funding = project dies.
> 5. Just me solo, I'm not burned out yet.

## 第 4 轮：creative-director 重新定义决策问题

**Agent:**
> 谢谢。现在我明白这次决策真正攸关的是什么了。让我先把这个问题界定清楚：
>
> **核心问题：**
> 我们应该完整交付 crafting 并推迟 Alpha，还是交付简化版 crafting 赶上 Alpha，抑或直接砍掉 crafting，承担投资人看不到完整项目愿景的风险？
>
> **真正的利害关系：**
> - **愿景完整性**：投资人是否至少能看到支柱 2？
> - **排期可信度**：我们是否能够兑现 Alpha 日期承诺？
> - **项目生存**：没有资金 = 没有游戏
> - **质量标准**：这次演示中，“粗糙但能跑”是否可接受？
>
> **该场景下的决策标准（按优先级排序）：**
> 1. **投资人信心**（最高——项目能否活下去取决于此）
> 2. **支柱呈现**（高——他们必须看到完整愿景）
> 3. **排期完整性**（中——重要，但不如资金关键）
> 4. **打磨质量**（最低——垂直切片可以比较粗糙）
>
> 现在我来给出三个战略方案……

## 第 5 轮：creative-director 提出选项并分析

**Agent:**
> **方案 A：实现完整 Crafting System（3 周，Alpha 延后 1 周）**
>
> **执行方式：**
> - 实现完整的基于 tag 的系统和全部 50 个 recipes
> - 完整 UI 打磨，落实 GDD 中所有功能
> - 错过 Alpha 日期，投资人演示改期（+1 周）
>
> **优点：**
> - ✅ 支柱 2 得到完整呈现，并达到接近正式版本的质量
> - ✅ 无需在设计上妥协
> - ✅ 第一印象更精致
>
> **缺点：**
> - ❌ 违背与投资人的时间承诺（他们是按原定日期专程飞来）
> - ❌ 会传递排期管理不稳的信号（“如果 Alpha 都跳票，Release 会不会也跳？”）
> - ❌ 相比粗糙演示，更可能损害投资人信任
>
> **风险：极高**
> - 投资人可能不会改期（行程繁忙、还有其他机会）
> - 即便改期，延期本身也会削弱可信度
> - 在“硬日期”约束下，成功概率很低
>
> **结论：不推荐**——日期是硬性的，无法协商
>
> ---
>
> **方案 B：将 Crafting 简化为核心支柱表达（1.5 周，按时 Alpha）**
>
> **执行方式：**
> - 只实现核心的 tag discovery mechanic
> - recipes 从 50 个缩减为 10 个（足以展示系统）
> - 基础 UI（能用即可，不做打磨）
> - 不做渐进式提示解锁（为了演示清晰度，Skill 0 时所有 tag 直接可见）
> - 不做失败尝试反馈系统（只有成功/失败）
>
> **范围定义：“支柱 2 的垂直切片（Vertical Slice）”**
> - 玩家**可以**通过组合带 tag 的材料发现 recipes
> - 玩家**可以**学习 tag 模式并推导出新的 recipes
> - 支柱 2 的**灵魂**已经具备，只是还不够精致
>
> **优点：**
> - ✅ 能赶上 Alpha 截止日期（排期可信度保住）
> - ✅ 支柱 2 得到展示（投资人能看到完整愿景）
> - ✅ 核心 mechanic 可玩且可验证
> - ✅ 可以讲“Alpha → Beta 演进”的故事（“这是粗版，这是打磨版”）
>
> **缺点：**
> - ⚠️ 第一印象会比较“粗糙”（但垂直切片本来就允许粗糙）
> - ⚠️ 投资人可能觉得“内容有点少”（缓解方式：展示 Alpha 之后的扩展路线图）
>
> **风险：中等**
> - 投资人可能从 10 个 recipes 里看不出这个支柱的价值（缓解方式：用高质量 demo script 解释愿景）
> - 可能让人感觉“不完整”（缓解方式：明确框定为“验证概念的垂直切片”）
>
> **结论：推荐**——在所有约束之间取得了最佳平衡
>
> ---
>
> **方案 C：Alpha 砍掉 Crafting，专注打磨 Combat（0 周，按时 Alpha）**
>
> **执行方式：**
> - Alpha 只交付完整打磨过的支柱 1（Combat）
> - 额外 2 周全部用来强化 combat、补内容、提升表现
> - crafting 只用“设计文档 + 概念图”展示（不可玩）
>
> **优点：**
> - ✅ 零压力按时交付
> - ✅ 已有部分可以做到 AAA 级打磨感
> - ✅ 不会冒“半成品”印象的风险
>
> **缺点：**
> - ❌ 支柱 2 无法展示（50% 的愿景缺失）
> - ❌ 投资人看到的会变成“又一个战斗游戏”，缺乏差异化
> - ❌ 想为“潜力”而不是“已验证概念”融资会更难
> - ❌ 如果 combat 本身没打动对方，我们没有备选抓手
>
> **风险：高**
> - 投资人看不到这款游戏真正特别之处
> - 他们可能会想：“Combat 还行，但真正的 hook 在哪？”
> - 市面上能打的游戏很多——我们必须展示自己的差异化点
>
> **结论：不推荐**——对于“决定生死”的演示来说风险过高
>
> ---
>
> ## 我的建议：方案 B（简化后的 Crafting 核心）
>
> **理由：**
> 1. **投资人信心**：按承诺时间交付能体现可靠性
> 2. **支柱可见性**：粗糙但可运行 > 精致但缺失。投资人投的是**愿景**，不是打磨程度。
> 3. **演示叙事**：“这是 Alpha，接下来会发展到 Beta”这种进化路径很有说服力
> 4. **风险对冲**：如果 crafting 展示效果一般，combat 仍然是稳的；但如果直接砍掉 crafting（方案 C），而 combat 单独又没打动他们，我们就什么都没有了
> 5. **历史先例**：Hades、Dead Cells、Slay the Spire 在早期展示时都很粗糙，但投资人看重的是**系统**，不是打磨
>
> **方案 B 的牺牲：**
> - 打磨程度（对于垂直切片可接受）
> - 功能完整度（50 recipes → 10）
> - 渐进式解锁（延后到 Alpha 之后）
>
> **方案 B 保护了什么：**
> - 排期信誉
> - 支柱呈现
> - 愿景清晰度
> - 项目存活率（争取到资金）
>
> **如果你选择方案 B，实施计划如下：**
> 1. 我来创建一个 ADR，记录这次范围决策
> 2. 我更新 `design/gdd/crafting-system.md`，加上 “Alpha Scope” 标记
> 3. 我向 `gameplay-programmer` 说明简化后的实现目标
> 4. 我为你准备一份 demo script：如何把这套 10-recipe system 呈现成通向 50-recipe 愿景的证明
>
> **但最后拍板的人是你。** 你比我更了解这个投资人。如果你判断他们更看重打磨而不是支柱表达，方案 C 也许是对的；如果你觉得他们能接受延期 1 周，方案 A 在创意上最稳妥。
>
> 你的决定是什么？

## 第 6 轮：用户做出决定

**User:**
> Option B. The investor is technical and will appreciate the systems thinking even if it's rough. Let's simplify the crafting scope to make Alpha. Can you create the ADR and update the GDD?

## 第 7 轮：creative-director 记录决策

**Agent:**
> 很好的决定。我会把它完整记录下来，这样未来的你能清楚知道当时为什么这么选。
>
> **正在创建：**
> 1. ADR-007：Alpha Crafting Scope Reduction
> 2. 更新 `design/gdd/crafting-system.md`，加入 Alpha/Beta 范围标记
> 3. 更新 `production/milestones/alpha.md` 的成功标准
> 4. 面向投资人演示的 demo script 指引
>
> [Creates documents]
>
> **ADR 摘要：**
> ```markdown
> ## Decision
> 将 crafting system 在 Alpha 里程碑中简化为核心 tag discovery mechanic（10 个 recipes）。
> 完整实现（50 个 recipes + 渐进式解锁）延后到 Alpha 之后。
>
> ## Context
> - Alpha 还有 2 周（硬日期，且有投资人演示）
> - 完整 crafting 需要 3 周
> - 投资人演示对融资成败具有决定性意义
>
> ## Consequences
> Positive:
> - 能按时交付 Alpha，维护投资人信任
> - 两个支柱都能展示（虽粗糙但可玩）
> - 可以讲 Alpha→Beta 的演进叙事
>
> Negative:
> - 第一印象会偏“粗糙”
> - recipe 多样性有限
> - 缺少渐进式解锁系统
>
> ## Validation Criteria
> 如果满足以下条件，就说明这个决策是正确的：
> - 投资人演示成功展示了两个支柱
> - 成功获得下一阶段开发所需资金
> - Alpha 之后的 sprint 能在不返工的前提下完成完整系统
> ```
>
> **更新后的 GDD 标记：**
> ```markdown
> ## Detailed Rules
>
> ### Core Loop (**ALPHA SCOPE**)
> [核心 mechanic 描述]
>
> ### Progressive Unlocks (**POST-ALPHA**)
> [基于 Skill 的提示系统——延期]
>
> ### Recipe Catalog
> - Alpha: 10 recipes（展示 tag 多样性）
> - Beta: 50 recipes（完整内容）
> ```
>
> **Demo Script 指引：**
> ```markdown
> ## 向投资人展示 Crafting（10-recipe Alpha）
>
> **将其框定为概念验证（proof-of-concept）：**
> “这里展示的是 crafting 支柱的一个垂直切片。你现在会看到 10 个 recipes，
> 但这套 SYSTEM 可以通过 tag 组合支持几乎无限扩展。请看玩家如何推导模式……”
>
> **少说，多演示：**
> - 现场演示：即时发现 2 个 recipes
> - 说明：“注意，Fire+Water 制作出了 Steam Potion。现在玩家知道
>   Fire+Water 是有效组合，于是他们会进一步推导 Fire+Earth 也许也可行……”
> - 连接回支柱：“这就是 Emergent Discovery——游戏教给玩家规则，
>   玩家像科学家一样进行推导。”
>
> **Roadmap slide：**
> “Alpha: 10 recipes（概念验证）
>  Beta: 50 recipes（内容扩展）
>  Release: 100+ recipes（包含社区设计 recipes）”
>
> **强调这是 systems game：**
> “我们做的不是内容驱动型游戏，而是系统驱动型游戏。tag system
> 可以产生无数种组合。我们构建的是一个让玩家持续发现的系统平台，
> 而不是一个 recipe 数据库。”
> ```
>
> 我可以继续把这些文档写入文件吗？

## 第 8 轮：用户批准，代理完成工作

**User:**
> Yes, create all those documents and also notify the gameplay-programmer about the scope change.

**Agent:**
> ✅ 已完成！已创建/更新：
> - `docs/architecture/adr-007-alpha-crafting-scope.md`
> - `design/gdd/crafting-system.md`（加入 Alpha/Beta 范围标记）
> - `production/milestones/alpha.md`（更新成功标准）
> - `production/demo-script-investor-alpha.md`（新增演示指引文件）
>
> **已发送通知：**
>
> 发给 `gameplay-programmer`：
> > “Alpha 阶段的 crafting 范围已简化：只做核心 tag mechanic + 10 个 recipes。
> > 渐进式解锁和完整 recipe 集延后到 Alpha 之后。更新后的
> > GDD 已包含实现指引。预计 1.5 周可完成 Alpha 范围实现。”
>
> 发给 `producer`：
> > “已做出战略决策：通过简化 crafting 范围来确保按时交付 Alpha。
> > 决策理由见 ADR-007。Sprint plan 需要更新，以反映新的范围。”
>
> **下一步：**
> 1. `gameplay-programmer` 可以开始实现简化后的 crafting
> 2. 你可以在投资人会议前练习 demo script
> 3. `producer` 将更新 sprint plan，拆分新的任务结构
>
> **验证标准：**
> 如果满足以下条件，我们就知道这次决策是正确的：
> - Alpha 按时交付，且两个支柱都可玩
> - 投资人演示成功传达了项目愿景
> - 成功获得后续开发资金
>
> 祝你演示顺利！针对这个受众，这确实是正确的选择——他们要看的是愿景，不是打磨。

---

## 会话总结

**做得好的地方：**
- creative-director 在提出方案前先阅读了背景文档
- 通过 5 个澄清问题弄清了约束条件
- 正确界定了决策问题（利害关系、评估标准）
- 提出了 3 个明确不同的方案，并坦诚分析利弊
- 给出清晰建议和理由，但最终决策权交还给用户
- 通过 ADR 以及对相关文档的更新，完整记录了决策
- 额外提供了 demo script，帮助用户以更积极的方式向投资人呈现结果

**关键协作时刻：**
- 第 2 轮：代理在跳到解决方案前先完整收集背景
- 第 3 轮：用户明确提供了决策标准优先级（资金 > 排期 > 打磨）
- 第 5 轮：代理给出 3 个方案并提出建议，但明确说明“最终由你决定”
- 第 6 轮：用户做出战略决策
- 第 7 轮：代理提供 demo script，支持用户后续演示
- 第 8 轮：代理将决策同步给受影响的相关方

**战略决策质量：**
- 最终由用户拍板
- 代理基于游戏开发理论和案例先例提供专家分析
- 取舍公开透明、实话实说
- 决策被记录下来，方便后续追溯
- 还定义了验证成功与否的标准

**创建/更新的文件：**
- ADR-007（决策记录）
- 更新后的 crafting GDD（加入范围标记）
- 更新后的 Alpha 里程碑定义
- 面向投资人演示的 demo script

**上下文使用量：** 约 30%
**用户满意度：** 高——在充分信息支持下做出了有信心的决策
