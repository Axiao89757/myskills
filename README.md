# MySkills

## 高频工作流

| 我想做什么 | 怎么用 |
|---|---|
| 开发新功能 | `grill-me` 澄清需求 → `to-spec` 写规格 → `to-tickets` 拆任务 → `implement-spec` 实现。开发时用 `tdd`，最后用 `code-review`。 |
| 梳理复杂业务 | 用 `grill-with-docs` 开场，边问边记录术语和决策，再写规格。 |
| 做网页 | 用 `prototype` 试交互，方向确定后用 `gemini-frontend-design` 完成页面并检查渲染效果。 |
| 修 Bug | `diagnosing-bugs` 复现并定位 → `tdd` 补回归测试并修复 → `blast-radius` 检查关联功能。 |
| 接手旧代码 | 用 `how` 看调用链，用 `why` 查历史原因。想一起听懂就用 `pstack-teach`。 |
| 换会话或恢复工作 | 离开前用 `handoff` 写交接。回来后读交接，缺少记录时用 `recall`。只看本轮进展用 `ketchup`。 |

## 39 个 Skill

点击名称查看本库说明，点击来源查看引入时的上游目录。两个上游的 `teach` 在本库分别叫 `matt-teach` 和 `pstack-teach`。

### 需求与交付

| Skill | 作用 | 来源与版本 |
|---|---|---|
| [setup-matt-pocock-skills](skills/setup-matt-pocock-skills/SKILL.md) | 配置任务跟踪、标签和文档目录 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/setup-matt-pocock-skills) |
| [grill-me](skills/grill-me/SKILL.md) | 追问未定的需求与方案 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grill-me) |
| [grilling](skills/grilling/SKILL.md) | 按决策依赖分轮提问 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grilling) |
| [grill-with-docs](skills/grill-with-docs/SKILL.md) | 调用 grilling 和 domain-modeling，边问边记 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/grill-with-docs) |
| [domain-modeling](skills/domain-modeling/SKILL.md) | 核对代码与业务定义，维护术语表和决策记录 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/domain-modeling) |
| [prototype](skills/prototype/SKILL.md) | 用一次性原型验证交互或逻辑 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/prototype) |
| [gemini-frontend-design](skills/gemini-frontend-design/SKILL.md) | 设计布局、字体、配色和动效，检查实际渲染 | [google-gemini/demolab · 482f4ef](https://github.com/google-gemini/demolab/tree/482f4ef68d6faf4daca4443aca7a63d073f8f21d/skills/gemini-frontend-design) |
| [to-spec](skills/to-spec/SKILL.md) | 把讨论结果写成规格并发布到任务系统 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-spec) |
| [to-tickets](skills/to-tickets/SKILL.md) | 拆成可独立验收的任务，标出依赖 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/to-tickets) |
| [implement-spec](skills/implement-spec/SKILL.md) | 按规格和任务依赖组织实现与审查 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/implement-spec) |

### 开发与验证

| Skill | 作用 | 来源与版本 |
|---|---|---|
| [tdd](skills/tdd/SKILL.md) | 先写失败测试，再实现和重构 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/tdd) |
| [how](skills/how/SKILL.md) | 追踪代码执行路径和模块职责 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/how) |
| [why](skills/why/SKILL.md) | 查提交和 PR 讨论，区分原始决策与推测 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/why) |
| [arena](skills/arena/SKILL.md) | 让多个 Agent 独立完成同一任务，择优组合 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/arena) |
| [no-comments](skills/no-comments/SKILL.md) | 调用 Comment Sicko 审查注释，修正采纳的问题 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-comments) |
| [diagnosing-bugs](skills/diagnosing-bugs/SKILL.md) | 建立可重复的复现步骤，逐个排查原因 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/diagnosing-bugs) |
| [create-verification-skill](skills/create-verification-skill/SKILL.md) | 创建按用户操作验证项目的 Skill | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/create-verification-skill) |
| [maintain-verification-skill](skills/maintain-verification-skill/SKILL.md) | 逐项实测并更新项目验证步骤和功能清单 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/maintain-verification-skill) |
| [benchmark-checklist](skills/benchmark-checklist/SKILL.md) | 核查性能测量是否可信、可重复 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/benchmark-checklist) |
| [code-review](skills/code-review/SKILL.md) | 对照仓库规范和需求检查改动 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/code-review) |
| [blast-radius](skills/blast-radius/SKILL.md) | 追查间接影响，用真实代码验证关键假设 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/blast-radius) |
| [improve-codebase-architecture](skills/improve-codebase-architecture/SKILL.md) | 生成架构改进报告，再讨论选中的方案 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/improve-codebase-architecture) |

### 学习、写作与沟通

| Skill | 作用 | 来源与版本 |
|---|---|---|
| [pstack-teach](skills/pstack-teach/SKILL.md) | 结合 how 和 why 讲清实现与设计原因 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/teach) |
| [matt-teach](skills/matt-teach/SKILL.md) | 在工作区组织课程、练习和参考资料 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/teach) |
| [writing-for-agents](skills/writing-for-agents/SKILL.md) | 编写 Agent 能准确执行的说明 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/writing-for-agents) |
| [unslop](skills/unslop/SKILL.md) | 删除套话，改写生硬的表达 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/unslop) |
| [caveman](skills/caveman/SKILL.md) | 先给结论，精简聊天回复并保留技术细节 | [JuliusBrussee/caveman · c5fea1e](https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman) |

### 指令与反馈

| Skill | 作用 | 来源与版本 |
|---|---|---|
| [in-your-own-words](skills/in-your-own-words/SKILL.md) | 让 Agent 复述我的目标和问题 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/in-your-own-words) |
| [bro](skills/bro/SKILL.md) | 用大白话重说上一条回复 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/bro) |
| [reframe](skills/reframe/SKILL.md) | 找到问题的专业说法和对应案例 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reframe) |
| [sharpen](skills/sharpen/SKILL.md) | 保持范围不变，把任务要求写得更精准 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/sharpen) |
| [correct](skills/correct/SKILL.md) | 用结构、类型或测试阻止同类错误 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/correct) |
| [no-prose](skills/no-prose/SKILL.md) | 把可执行的规则改成自动检查，精简剩余说明 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-prose) |

### 交接与复盘

| Skill | 作用 | 来源与版本 |
|---|---|---|
| [show-me-your-work](skills/show-me-your-work/SKILL.md) | 逐条记录决策、理由、证据和结果 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/show-me-your-work) |
| [ketchup](skills/ketchup/SKILL.md) | 汇总自上次发言以来的变化和待决定事项 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/ketchup) |
| [recall](skills/recall/SKILL.md) | 结合可访问的历史对话、项目现状与共享记录恢复进度 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/recall) |
| [reflect](skills/reflect/SKILL.md) | 从当前对话提炼经验，提出对已有 Skill 的具体修改 | [backnotprop/pstack · a1940ee](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/reflect) |
| [handoff](skills/handoff/SKILL.md) | 将当前会话压缩成交接文档 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/handoff) |
| [retro](skills/retro/SKILL.md) | 复盘会话，提出工具、导航和检查改进 | [mattpocock/skills · 7dd7987](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/retro) |

## 手动更新

需要更新时，把下面这段交给 Agent，也可以只指定一个 Skill。

> 按 README 的来源链接，对比每个 Skill 的引入版本、上游默认分支最新版和本库当前内容。检查整个目录，保留个人修改、本地名称和许可证。合并能明确判断的更新，列出有冲突的部分。核对完成后，只更新已同步条目的版本链接，并总结变化。
