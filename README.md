# MySkills

**40 个 Skill** · 9 个可自动匹配 · 31 个仅手动触发 · 8 个分类 · 14 个高频 Skill · 6 条常用工作流

[想清需求](#想清需求) · [开发功能](#开发功能) · [做界面](#做界面) · [修复与审查](#修复与审查) · [读懂代码](#读懂代码) · [调整沟通](#调整沟通) · [交接与复盘](#交接与复盘) · [改进Agent](#改进agent)

## 高频工作流

- **开发新功能**　`grill-me` → `to-spec` → `to-tickets` → `implement-spec`
- **梳理业务规则**　`grill-with-docs` → `to-spec`
- **做网页**　`prototype` → `gemini-frontend-design`
- **修 Bug**　`diagnosing-bugs` → `tdd` → `code-review`
- **读代码**　`how` 看实现，`why` 查原因
- **换会话**　`handoff` 交接，`recall` 找回进度

## 想清需求

- 问清需求 → **[grill-me](skills/grill-me/SKILL.md)**　“谁能导出订单？能导出哪些字段？” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grill-me)
- 边问边记决策 → **[grill-with-docs](skills/grill-with-docs/SKILL.md)**　“把部分退款的规则和理由写下来。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/grill-with-docs)
- 统一业务术语 → [domain-modeling](skills/domain-modeling/SKILL.md)　“代码里的客户和账户是一回事吗？” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/domain-modeling)
- 分轮追问 → [grilling](skills/grilling/SKILL.md)　“先定角色，再按角色逐项确认权限。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grilling)

## 开发功能

- 写需求规格 → **[to-spec](skills/to-spec/SKILL.md)**　“把刚才的导出规则写成可验收的规格。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-spec)
- 拆开发任务 → **[to-tickets](skills/to-tickets/SKILL.md)**　“哪些任务能并行，哪些要先做？” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-tickets)
- 按规格实现 → **[implement-spec](skills/implement-spec/SKILL.md)**　“按依赖顺序完成导出任务并验证。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/implement-spec)
- 分诊 Issue / PR → [triage](skills/triage/SKILL.md)　“看看 #42 是 Bug 还是新需求，核实后写好交付说明。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/triage)
- 初始化项目 → [setup-matt-pocock-skills](skills/setup-matt-pocock-skills/SKILL.md)　“配好任务跟踪、标签和文档目录。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/setup-matt-pocock-skills)

## 做界面

- 试交互 → **[prototype](skills/prototype/SKILL.md)**　“做个能点的筛选抽屉，先用假数据。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/prototype)
- 做正式页面 → **[gemini-frontend-design](skills/gemini-frontend-design/SKILL.md)**　“重做商品列表页，检查手机端布局。” [来源](https://github.com/google-gemini/demolab/tree/482f4ef68d6faf4daca4443aca7a63d073f8f21d/skills/gemini-frontend-design)
- 比较多个方案 → [arena](skills/arena/SKILL.md)　“让三个 Agent 各做一版首页，再择优组合。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/arena)

## 修复与审查

- 定位 → **[diagnosing-bugs](skills/diagnosing-bugs/SKILL.md)**　“Bug 切换账号偶尔串头像，怎么稳定复现？” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/diagnosing-bugs)
- 先写测试 → **[tdd](skills/tdd/SKILL.md)**　“用失败测试复现重复扣款，再修复。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/tdd)
- 审查当前改动 → **[code-review](skills/code-review/SKILL.md)**　“这个 PR 漏了哪些权限检查？” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/code-review)
- 排查连带影响 → [blast-radius](skills/blast-radius/SKILL.md)　“新增退款状态会弄坏旧版客户端吗？” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/blast-radius)
- 核实性能数据 → [benchmark-checklist](skills/benchmark-checklist/SKILL.md)　“首屏快了 40%，两次测试条件一致吗？” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/benchmark-checklist)
- 新建验收流程 → [create-verification-skill](skills/create-verification-skill/SKILL.md)　“把注册到退出的操作做成可复用的验收 Skill。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/create-verification-skill)
- 更新验收流程 → [maintain-verification-skill](skills/maintain-verification-skill/SKILL.md)　“改成验证码登录后，重跑并修订旧步骤。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/maintain-verification-skill)

## 读懂代码

- 看执行流程 → **[how](skills/how/SKILL.md)**　“点保存后，数据经过哪些模块？” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/how)
- 查设计原因 → **[why](skills/why/SKILL.md)**　“当初为什么选 Redis？找出相关提交。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/why)
- 讲透现有代码 → [pstack-teach](skills/pstack-teach/SKILL.md)　“结合实现和历史，讲清登录会话是怎么设计的。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/teach)
- 系统学新知识 → [matt-teach](skills/matt-teach/SKILL.md)　“把数据库事务分成三课，每课一道练习。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/teach)
- 规划重构 → [improve-codebase-architecture](skills/improve-codebase-architecture/SKILL.md)　“退款逻辑散在三处，先改哪里最合适？” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/improve-codebase-architecture)
- 审查代码注释 → [no-comments](skills/no-comments/SKILL.md)　“去掉重复解释代码的注释，保留兼容性原因。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-comments)

## 调整沟通

- 确认理解 → [in-your-own-words](skills/in-your-own-words/SKILL.md)　“动手前，复述一下我要解决的问题。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/in-your-own-words)
- 写准指令 → [sharpen](skills/sharpen/SKILL.md)　“把“优化列表”改成只针对首屏加载的验收要求。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/sharpen)
- 找专业说法 → [reframe](skills/reframe/SKILL.md)　“两人编辑时后保存的覆盖前一个，这叫什么？” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reframe)
- 听懂上一条 → [bro](skills/bro/SKILL.md)　“用抢最后一张票的例子解释刚才那段话。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/bro)
- 持续精简回复 → [caveman](skills/caveman/SKILL.md)　“接下来先给结论，保留命令和报错原文。” [来源](https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman)
- 润色文稿 → [unslop](skills/unslop/SKILL.md)　“删掉发版说明里的套话，保留具体变化。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/unslop)

## 交接与复盘

- 准备换会话 → **[handoff](skills/handoff/SKILL.md)**　“给下个会话留下复现命令和未解决的问题。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/handoff)
- 恢复旧任务 → **[recall](skills/recall/SKILL.md)**　“上周的导出功能做到哪了？对照当前分支看看。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/recall)
- 追上本轮进度 → [ketchup](skills/ketchup/SKILL.md)　“我离开后改了什么？还有什么等我决定？” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/ketchup)
- 记录关键决策 → [show-me-your-work](skills/show-me-your-work/SKILL.md)　“迁移过程中记下每次选择的依据和验证结果。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/show-me-your-work)
- 复盘工作过程 → [retro](skills/retro/SKILL.md)　“这次为什么返工五轮？哪个检查可以提前？” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/retro)

## 改进Agent

- 改进已有 → [reflect](skills/reflect/SKILL.md)　“Skill 这次纠正的经验应该写进哪个 Skill？” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reflect)
- 防止反复犯错 → [correct](skills/correct/SKILL.md)　“用类型或测试阻止把分当成元传给接口。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/correct)
- 写 → [writing-for-agents](skills/writing-for-agents/SKILL.md)　“Agent 指南 在 AGENTS.md 写清测试命令和通过标准。” [来源](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/writing-for-agents)
- 精简规则文档 → [no-prose](skills/no-prose/SKILL.md)　“把能自动检查的格式要求移到 lint 配置里。” [来源](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-prose)
