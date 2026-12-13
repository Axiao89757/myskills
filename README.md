# MySkills

## 高频工作流

- **开发新功能**　`grill-me` 澄清需求 → `to-spec` 写规格 → `to-tickets` 拆任务 → `implement-spec` 实现。开发时用 `tdd`，最后用 `code-review`。
  - 示例　“我要给订单页加 CSV 导出。先用 grill-me 问清范围，再写规格、拆任务，最后用测试验证导出结果。”
- **梳理复杂业务**　用 `grill-with-docs` 开场，边问边记录术语和决策，再写规格。
  - 示例　“用 grill-with-docs 梳理部分退款规则，把优惠券、运费和积分的处理方式记下来。”
- **做网页**　用 `prototype` 试交互，方向确定后用 `gemini-frontend-design` 完成页面并检查渲染效果。
  - 示例　“先用 prototype 试一下手机端筛选抽屉，确认好用后再用 gemini-frontend-design 完成商品列表页。”
- **修 Bug**　`diagnosing-bugs` 复现并定位 → `tdd` 补回归测试并修复 → `blast-radius` 检查关联功能。
  - 示例　“连续点两次保存会生成两条记录。先复现，再补回归测试，修复后检查批量导入是否受影响。”
- **接手旧代码**　用 `how` 看调用链，用 `why` 查历史原因。想一起听懂就用 `pstack-teach`。
  - 示例　“用 how 追踪登录请求，再用 why 查清当初为什么把会话放进 Redis。”
- **换会话或恢复工作**　离开前用 `handoff` 写交接。回来后读交接，缺少记录时用 `recall`。只看本轮进展用 `ketchup`。
  - 示例　“我要换会话了。用 handoff 记录导出功能做到哪一步、哪些测试没过，以及下一步先查什么。”

## 39 个 Skill

点击名称查看本库说明，点击来源查看引入时的上游目录。两个上游的 `teach` 在本库分别叫 `matt-teach` 和 `pstack-teach`。

### 需求与交付

- **[setup-matt-pocock-skills](skills/setup-matt-pocock-skills/SKILL.md)**　配置任务跟踪、标签和文档目录。
  - 示例　“用 `setup-matt-pocock-skills`，这个项目用 GitHub Issues 跟踪任务，帮我配置标签和规格文档目录。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/setup-matt-pocock-skills)
- **[grill-me](skills/grill-me/SKILL.md)**　追问未定的需求与方案。
  - 示例　“用 `grill-me`，我想让订单支持批量导出。先问清谁能导出、能导出哪些字段。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grill-me)
- **[grilling](skills/grilling/SKILL.md)**　按决策依赖分轮提问。
  - 示例　“用 `grilling`，先问我哪些人能看报表，确定权限后再问导出范围，每轮只问一个问题。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grilling)
- **[grill-with-docs](skills/grill-with-docs/SKILL.md)**　调用 grilling 和 domain-modeling，边问边记。
  - 示例　“用 `grill-with-docs`，跟我逐条确认会员续费规则，把术语和已经确定的取舍写进项目文档。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/grill-with-docs)
- **[domain-modeling](skills/domain-modeling/SKILL.md)**　核对代码与业务定义，维护术语表和决策记录。
  - 示例　“用 `domain-modeling`，检查代码里的“客户”和“账户”能否一一对应，把结论和反例写进术语表。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/domain-modeling)
- **[prototype](skills/prototype/SKILL.md)**　用一次性原型验证交互或逻辑。
  - 示例　“用 `prototype`，用假数据做两个可点击的筛选方案，让我比较侧栏和顶部筛选条。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/prototype)
- **[gemini-frontend-design](skills/gemini-frontend-design/SKILL.md)**　设计布局、字体、配色和动效，检查实际渲染。
  - 示例　“用 `gemini-frontend-design`，重做摄影作品首页，让照片占据首屏，并检查手机上的裁切效果。”
  - 来源　[google-gemini/demolab · 482f4ef](https://github.com/google-gemini/demolab/tree/482f4ef68d6faf4daca4443aca7a63d073f8f21d/skills/gemini-frontend-design)
- **[to-spec](skills/to-spec/SKILL.md)**　把讨论结果写成规格并发布到任务系统。
  - 示例　“用 `to-spec`，把刚确认的 CSV 导出需求写成规格，包含权限、空结果和验收条件，发布到项目任务系统。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-spec)
- **[to-tickets](skills/to-tickets/SKILL.md)**　拆成可独立验收的任务，标出依赖。
  - 示例　“用 `to-tickets`，把导出规格拆成可独立验收的任务，标出哪些能并行做。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-tickets)
- **[implement-spec](skills/implement-spec/SKILL.md)**　按规格和任务依赖组织实现与审查。
  - 示例　“用 `implement-spec`，按依赖顺序完成导出任务，逐项跑验收测试并审查改动。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/implement-spec)

### 开发与验证

- **[tdd](skills/tdd/SKILL.md)**　先写失败测试，再实现和重构。
  - 示例　“用 `tdd`，先写一个能复现重复提交的失败测试，再用最小改动让它通过。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/tdd)
- **[how](skills/how/SKILL.md)**　追踪代码执行路径和模块职责。
  - 示例　“用 `how`，从点击“保存”开始，带我沿着调用链找到最终写数据库的位置。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/how)
- **[why](skills/why/SKILL.md)**　查提交和 PR 讨论，区分原始决策与推测。
  - 示例　“用 `why`，查一下提交和 PR，找出订单号从自增整数改成字符串的原因。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/why)
- **[arena](skills/arena/SKILL.md)**　让多个 Agent 独立完成同一任务，择优组合。
  - 示例　“用 `arena`，让三个 Agent 分别设计空状态页面，比较后把最好的文案和布局合到一版。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/arena)
- **[no-comments](skills/no-comments/SKILL.md)**　调用 Comment Sicko 审查注释，修正采纳的问题。
  - 示例　“用 `no-comments`，检查这次改动里的注释，删掉重复代码含义的部分，保留解释兼容性限制的内容。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-comments)
- **[diagnosing-bugs](skills/diagnosing-bugs/SKILL.md)**　建立可重复的复现步骤，逐个排查原因。
  - 示例　“用 `diagnosing-bugs`，切换账号后偶尔看到上个账号的头像。先找到稳定复现步骤，再定位是哪层缓存没有刷新。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/diagnosing-bugs)
- **[create-verification-skill](skills/create-verification-skill/SKILL.md)**　创建按用户操作验证项目的 Skill。
  - 示例　“用 `create-verification-skill`，把注册、登录、退出整理成可重复执行的验收 Skill，每步写明预期结果。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/create-verification-skill)
- **[maintain-verification-skill](skills/maintain-verification-skill/SKILL.md)**　逐项实测并更新项目验证步骤和功能清单。
  - 示例　“用 `maintain-verification-skill`，登录改成邮箱验证码了。实际跑一遍原有验收流程，更新失效步骤。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/maintain-verification-skill)
- **[benchmark-checklist](skills/benchmark-checklist/SKILL.md)**　核查性能测量是否可信、可重复。
  - 示例　“用 `benchmark-checklist`，报告说首屏快了 40%，检查两次测试的设备、缓存和样本量是否可比。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/benchmark-checklist)
- **[code-review](skills/code-review/SKILL.md)**　对照仓库规范和需求检查改动。
  - 示例　“用 `code-review`，对照导出规格审查当前分支，重点检查权限遗漏和空数据处理。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/code-review)
- **[blast-radius](skills/blast-radius/SKILL.md)**　追查间接影响，用真实代码验证关键假设。
  - 示例　“用 `blast-radius`，订单状态新增“部分退款”，查出哪些旧客户端和报表会受影响，并验证关键路径。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/blast-radius)
- **[improve-codebase-architecture](skills/improve-codebase-architecture/SKILL.md)**　生成架构改进报告，再讨论选中的方案。
  - 示例　“用 `improve-codebase-architecture`，退款逻辑散在三个模块里。分析依赖，列出能独立推进的重构方案。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/improve-codebase-architecture)

### 学习、写作与沟通

- **[pstack-teach](skills/pstack-teach/SKILL.md)**　结合 how 和 why 讲清实现与设计原因。
  - 示例　“用 `pstack-teach`，结合代码和提交记录，给我讲清订单为什么要先写本地事件表再发消息。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/teach)
- **[matt-teach](skills/matt-teach/SKILL.md)**　在工作区组织课程、练习和参考资料。
  - 示例　“用 `matt-teach`，用这个项目教我数据库事务，分三课，每课留一道能在本地运行的练习。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/teach)
- **[writing-for-agents](skills/writing-for-agents/SKILL.md)**　编写 Agent 能准确执行的说明。
  - 示例　“用 `writing-for-agents`，重写 AGENTS.md 的测试说明，让新 Agent 能判断该跑哪些命令、怎样算通过。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/writing-for-agents)
- **[unslop](skills/unslop/SKILL.md)**　删除套话，改写生硬的表达。
  - 示例　“用 `unslop`，删掉这篇发版说明里的套话，保留用户能感受到的变化和具体数字。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/unslop)
- **[caveman](skills/caveman/SKILL.md)**　先给结论，精简聊天回复并保留技术细节。
  - 示例　“用 `caveman`，接下来先给结论，只保留必要的命令、错误原文和下一步。”
  - 来源　[JuliusBrussee/caveman · c5fea1e](https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman)

### 指令与反馈

- **[in-your-own-words](skills/in-your-own-words/SKILL.md)**　让 Agent 复述我的目标和问题。
  - 示例　“用 `in-your-own-words`，动手前先复述一下，我希望 Orca 和终端分别使用哪个模型提供方？”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/in-your-own-words)
- **[bro](skills/bro/SKILL.md)**　用大白话重说上一条回复。
  - 示例　“用 `bro`，把刚才关于事务隔离的回答用两个人同时抢最后一张票的例子讲一遍。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/bro)
- **[reframe](skills/reframe/SKILL.md)**　找到问题的专业说法和对应案例。
  - 示例　“用 `reframe`，两个人同时编辑，后保存的人把前一个人的修改冲掉了。这个问题专业上叫什么？”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reframe)
- **[sharpen](skills/sharpen/SKILL.md)**　保持范围不变，把任务要求写得更精准。
  - 示例　“用 `sharpen`，把“优化订单列表”改成能验收的指令，只关注首次加载速度，缺少的指标留给我确认。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/sharpen)
- **[correct](skills/correct/SKILL.md)**　用结构、类型或测试阻止同类错误。
  - 示例　“用 `correct`，金额单位又被弄混了。用类型或测试防止把分当成元传给接口。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/correct)
- **[no-prose](skills/no-prose/SKILL.md)**　把可执行的规则改成自动检查，精简剩余说明。
  - 示例　“用 `no-prose`，把 AGENTS.md 里能由格式化工具检查的规则移到配置里，精简剩余说明。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-prose)

### 交接与复盘

- **[show-me-your-work](skills/show-me-your-work/SKILL.md)**　逐条记录决策、理由、证据和结果。
  - 示例　“用 `show-me-your-work`，迁移数据库时，把每项关键选择、备选方案、验证命令和结果记到迁移日志里。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/show-me-your-work)
- **[ketchup](skills/ketchup/SKILL.md)**　汇总自上次发言以来的变化和待决定事项。
  - 示例　“用 `ketchup`，我离开这段时间改了什么？把还需要我决定的事项和选项列出来。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/ketchup)
- **[recall](skills/recall/SKILL.md)**　结合可访问的历史对话、项目现状与共享记录恢复进度。
  - 示例　“用 `recall`，帮我找回上周做的订单导出任务，结合历史会话和当前分支确认还差什么。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/recall)
- **[reflect](skills/reflect/SKILL.md)**　从当前对话提炼经验，提出对已有 Skill 的具体修改。
  - 示例　“用 `reflect`，这次我反复提醒你保留上游版本。找出适合记录这条经验的现有 Skill，给出具体改法。”
  - 来源　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reflect)
- **[handoff](skills/handoff/SKILL.md)**　将当前会话压缩成交接文档。
  - 示例　“用 `handoff`，把当前排查进度交给下个会话，附上复现命令、已排除的原因和下一步。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/handoff)
- **[retro](skills/retro/SKILL.md)**　复盘会话，提出工具、导航和检查改进。
  - 示例　“用 `retro`，这次修复为什么跑了五轮测试才发现配置错误？建议一个能更早发现它的检查。”
  - 来源　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/retro)

## 手动更新

需要更新时，把下面这段交给 Agent，也可以只指定一个 Skill。

> 按 README 的来源链接，对比每个 Skill 的引入版本、上游默认分支最新版和本库当前内容。检查整个目录，保留个人修改、本地名称和许可证。合并能明确判断的更新，列出有冲突的部分。核对完成后，只更新已同步条目的版本链接，并总结变化。
