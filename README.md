# MySkills

## 高频工作流

- **开发新功能**　`grill-me` → `to-spec` → `to-tickets` → `implement-spec`
- **梳理业务规则**　`grill-with-docs` → `to-spec`
- **做网页**　`prototype` → `gemini-frontend-design`
- **修 Bug**　`diagnosing-bugs` → `tdd` → `code-review`
- **读代码**　`how` 看实现，`why` 查原因
- **换会话**　`handoff` 交接，`recall` 找回进度

## Skill 清单

### 需求与交付

- **[setup-matt-pocock-skills](skills/setup-matt-pocock-skills/SKILL.md)**　配置任务跟踪、标签和文档目录。
  - 示例　这个项目用 GitHub Issues 跟踪任务，帮我配置标签和规格文档目录。
- **[grill-me](skills/grill-me/SKILL.md)**　追问未定的需求与方案。
  - 示例　我想让订单支持批量导出。先问清谁能导出、能导出哪些字段。
- **[grilling](skills/grilling/SKILL.md)**　按决策依赖分轮提问。
  - 示例　先问我哪些人能看报表，确定权限后再问导出范围，每轮只问一个问题。
- **[grill-with-docs](skills/grill-with-docs/SKILL.md)**　调用 grilling 和 domain-modeling，边问边记。
  - 示例　跟我逐条确认会员续费规则，把术语和已经确定的取舍写进项目文档。
- **[domain-modeling](skills/domain-modeling/SKILL.md)**　核对代码与业务定义，维护术语表和决策记录。
  - 示例　检查代码里的“客户”和“账户”能否一一对应，把结论和反例写进术语表。
- **[prototype](skills/prototype/SKILL.md)**　用一次性原型验证交互或逻辑。
  - 示例　用假数据做两个可点击的筛选方案，让我比较侧栏和顶部筛选条。
- **[gemini-frontend-design](skills/gemini-frontend-design/SKILL.md)**　设计布局、字体、配色和动效，检查实际渲染。
  - 示例　重做摄影作品首页，让照片占据首屏，并检查手机上的裁切效果。
- **[to-spec](skills/to-spec/SKILL.md)**　把讨论结果写成规格并发布到任务系统。
  - 示例　把刚确认的 CSV 导出需求写成规格，包含权限、空结果和验收条件，发布到项目任务系统。
- **[to-tickets](skills/to-tickets/SKILL.md)**　拆成可独立验收的任务，标出依赖。
  - 示例　把导出规格拆成可独立验收的任务，标出哪些能并行做。
- **[implement-spec](skills/implement-spec/SKILL.md)**　按规格和任务依赖组织实现与审查。
  - 示例　按依赖顺序完成导出任务，逐项跑验收测试并审查改动。

### 开发与验证

- **[tdd](skills/tdd/SKILL.md)**　先写失败测试，再实现和重构。
  - 示例　先写一个能复现重复提交的失败测试，再用最小改动让它通过。
- **[how](skills/how/SKILL.md)**　追踪代码执行路径和模块职责。
  - 示例　从点击“保存”开始，带我沿着调用链找到最终写数据库的位置。
- **[why](skills/why/SKILL.md)**　查提交和 PR 讨论，区分原始决策与推测。
  - 示例　查一下提交和 PR，找出订单号从自增整数改成字符串的原因。
- **[arena](skills/arena/SKILL.md)**　让多个 Agent 独立完成同一任务，择优组合。
  - 示例　让三个 Agent 分别设计空状态页面，比较后把最好的文案和布局合到一版。
- **[no-comments](skills/no-comments/SKILL.md)**　调用 Comment Sicko 审查注释，修正采纳的问题。
  - 示例　检查这次改动里的注释，删掉重复代码含义的部分，保留解释兼容性限制的内容。
- **[diagnosing-bugs](skills/diagnosing-bugs/SKILL.md)**　建立可重复的复现步骤，逐个排查原因。
  - 示例　切换账号后偶尔看到上个账号的头像。先找到稳定复现步骤，再定位是哪层缓存没有刷新。
- **[create-verification-skill](skills/create-verification-skill/SKILL.md)**　创建按用户操作验证项目的 Skill。
  - 示例　把注册、登录、退出整理成可重复执行的验收 Skill，每步写明预期结果。
- **[maintain-verification-skill](skills/maintain-verification-skill/SKILL.md)**　逐项实测并更新项目验证步骤和功能清单。
  - 示例　登录改成邮箱验证码了。实际跑一遍原有验收流程，更新失效步骤。
- **[benchmark-checklist](skills/benchmark-checklist/SKILL.md)**　核查性能测量是否可信、可重复。
  - 示例　报告说首屏快了 40%，检查两次测试的设备、缓存和样本量是否可比。
- **[code-review](skills/code-review/SKILL.md)**　对照仓库规范和需求检查改动。
  - 示例　对照导出规格审查当前分支，重点检查权限遗漏和空数据处理。
- **[blast-radius](skills/blast-radius/SKILL.md)**　追查间接影响，用真实代码验证关键假设。
  - 示例　订单状态新增“部分退款”，查出哪些旧客户端和报表会受影响，并验证关键路径。
- **[improve-codebase-architecture](skills/improve-codebase-architecture/SKILL.md)**　生成架构改进报告，再讨论选中的方案。
  - 示例　退款逻辑散在三个模块里。分析依赖，列出能独立推进的重构方案。

### 学习、写作与沟通

- **[pstack-teach](skills/pstack-teach/SKILL.md)**　结合 how 和 why 讲清实现与设计原因。
  - 示例　结合代码和提交记录，给我讲清订单为什么要先写本地事件表再发消息。
- **[matt-teach](skills/matt-teach/SKILL.md)**　在工作区组织课程、练习和参考资料。
  - 示例　用这个项目教我数据库事务，分三课，每课留一道能在本地运行的练习。
- **[writing-for-agents](skills/writing-for-agents/SKILL.md)**　编写 Agent 能准确执行的说明。
  - 示例　重写 AGENTS.md 的测试说明，让新 Agent 能判断该跑哪些命令、怎样算通过。
- **[unslop](skills/unslop/SKILL.md)**　删除套话，改写生硬的表达。
  - 示例　删掉这篇发版说明里的套话，保留用户能感受到的变化和具体数字。
- **[caveman](skills/caveman/SKILL.md)**　先给结论，精简聊天回复并保留技术细节。
  - 示例　开启极简模式，接下来先给结论，保留必要的命令和错误原文。

### 指令与反馈

- **[in-your-own-words](skills/in-your-own-words/SKILL.md)**　让 Agent 复述我的目标和问题。
  - 示例　动手前先复述一下，我希望 Orca 和终端分别使用哪个模型提供方？
- **[bro](skills/bro/SKILL.md)**　用大白话重说上一条回复。
  - 示例　把刚才关于事务隔离的回答用两个人同时抢最后一张票的例子讲一遍。
- **[reframe](skills/reframe/SKILL.md)**　找到问题的专业说法和对应案例。
  - 示例　两个人同时编辑，后保存的人把前一个人的修改冲掉了。这个问题专业上叫什么？
- **[sharpen](skills/sharpen/SKILL.md)**　保持范围不变，把任务要求写得更精准。
  - 示例　把“优化订单列表”改成能验收的指令，只关注首次加载速度，缺少的指标留给我确认。
- **[correct](skills/correct/SKILL.md)**　用结构、类型或测试阻止同类错误。
  - 示例　金额单位又被弄混了。用类型或测试防止把分当成元传给接口。
- **[no-prose](skills/no-prose/SKILL.md)**　把可执行的规则改成自动检查，精简剩余说明。
  - 示例　把 AGENTS.md 里能由格式化工具检查的规则移到配置里，精简剩余说明。

### 交接与复盘

- **[show-me-your-work](skills/show-me-your-work/SKILL.md)**　逐条记录决策、理由、证据和结果。
  - 示例　迁移数据库时，把每项关键选择、备选方案、验证命令和结果记到迁移日志里。
- **[ketchup](skills/ketchup/SKILL.md)**　汇总自上次发言以来的变化和待决定事项。
  - 示例　我离开这段时间改了什么？把还需要我决定的事项和选项列出来。
- **[recall](skills/recall/SKILL.md)**　结合可访问的历史对话、项目现状与共享记录恢复进度。
  - 示例　帮我找回上周做的订单导出任务，结合历史会话和当前分支确认还差什么。
- **[reflect](skills/reflect/SKILL.md)**　从当前对话提炼经验，提出对已有 Skill 的具体修改。
  - 示例　这次我反复提醒你保留上游版本。找出适合记录这条经验的现有 Skill，给出具体改法。
- **[handoff](skills/handoff/SKILL.md)**　将当前会话压缩成交接文档。
  - 示例　把当前排查进度交给下个会话，附上复现命令、已排除的原因和下一步。
- **[retro](skills/retro/SKILL.md)**　复盘会话，提出工具、导航和检查改进。
  - 示例　这次修复为什么跑了五轮测试才发现配置错误？建议一个能更早发现它的检查。

<details>
<summary>触发方式与上游版本</summary>

更新时对比链接中的版本、上游最新版与本地修改，保留个人调整，并更新已同步的链接。

### 手动触发（30 个）

- `setup-matt-pocock-skills`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/setup-matt-pocock-skills)
- `grill-me`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grill-me)
- `grill-with-docs`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/grill-with-docs)
- `to-spec`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-spec)
- `to-tickets`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-tickets)
- `implement-spec`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/implement-spec)
- `how`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/how)
- `why`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/why)
- `arena`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/arena)
- `no-comments`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-comments)
- `create-verification-skill`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/create-verification-skill)
- `maintain-verification-skill`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/maintain-verification-skill)
- `benchmark-checklist`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/benchmark-checklist)
- `blast-radius`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/blast-radius)
- `improve-codebase-architecture`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/improve-codebase-architecture)
- `pstack-teach`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/teach)
- `matt-teach`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/teach)
- `unslop`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/unslop)
- `in-your-own-words`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/in-your-own-words)
- `bro`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/bro)
- `reframe`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reframe)
- `sharpen`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/sharpen)
- `correct`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/correct)
- `no-prose`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-prose)
- `show-me-your-work`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/show-me-your-work)
- `ketchup`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/ketchup)
- `recall`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/recall)
- `reflect`　[backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reflect)
- `handoff`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/handoff)
- `retro`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/retro)

### 可自动匹配（9 个）

- `grilling`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grilling)
- `domain-modeling`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/domain-modeling)
- `prototype`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/prototype)
- `gemini-frontend-design`　[google-gemini/demolab · 482f4ef](https://github.com/google-gemini/demolab/tree/482f4ef68d6faf4daca4443aca7a63d073f8f21d/skills/gemini-frontend-design)
- `tdd`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/tdd)
- `diagnosing-bugs`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/diagnosing-bugs)
- `code-review`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/code-review)
- `writing-for-agents`　[mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/writing-for-agents)
- `caveman`　[JuliusBrussee/caveman · c5fea1e](https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman)

</details>
