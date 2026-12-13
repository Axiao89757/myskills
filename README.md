# MySkills

在 main 分支维护自己的 Skill。上游分支 upstream 只保存按 sources.json 筛选、统一入口名称后的文件、许可证和 lock.json。锁文件记录四个仓库的 URL 和提交版本。需要 Python 3 和 Git。

## 更新

在 main 上运行以下命令，检查变更后再合并。同步需要网络，只更新本地 upstream。即使只变了上游提交号，也会刷新锁文件。

```sh
./kit sync
git diff main...upstream -- skills
git status --short
```

先提交个人修改，确认工作区干净、上游变更可信，再运行 `git merge --no-ff upstream`。同一位置的修改可能产生冲突，解决后提交或用 `git merge --abort` 取消。未来迁移仓库时需同时保留 main 和 upstream 两个分支。

## 个人修改

直接编辑 skills 下的文件，或新建 skills/自定义名称/SKILL.md。自创 Skill 无需写进 sources.json。用下面的命令记录修改和查看相对已合并上游的差异。

```sh
git add skills/handoff
git commit -m '调整交接格式'
git diff upstream...main -- skills
git log --first-parent --oneline main
```

## 分发

选择一个已有项目目录。以下命令按引擎任选，生成指向当前工作区的绝对符号链接。同名文件冲突会停止。新加 Skill 后重新运行，移除 Skill 后需手动清理对应链接。

```sh
./kit link codex /path/to/project
./kit link pi /path/to/project
./kit link claude /path/to/project
./kit link gemini /path/to/project
```

分别写入项目内 .agents/skills、.pi/skills、.claude/skills 和 .gemini/skills。避免将本机绝对链接提交到共享项目。修改和合并中的文件也会经链接可见。引擎是否加载链接、触发策略、子 Agent 和插件专用命令需分别验证。未打包上游仓库中 Skill 目录外的插件组件。
