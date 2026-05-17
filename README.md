# code-skills

我自己写的 Claude Code skills 集合，聚焦程序员日常场景。

## 是什么

[Claude Code Skills](https://docs.claude.com/en/docs/claude-code/skills) 是一种把可复用的工作流"教给"Claude 的方式。每个 skill 是一个目录，包含 `SKILL.md`（带 YAML frontmatter 的说明），Claude 会在合适的时机自动调用。

## 仓库结构

```
code-skills/
├── README.md
├── LICENSE
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

每个 skill 一个独立目录，目录名即 skill 名。

## 安装

把想用的 skill 复制到本地 skills 目录：

```bash
# 个人级（所有项目可用）
cp -r skills/<skill-name> ~/.claude/skills/

# 项目级（仅当前项目）
cp -r skills/<skill-name> .claude/skills/
```

或者直接 clone 后软链：

```bash
git clone https://github.com/lilwind7/code-skills.git
ln -s "$(pwd)/code-skills/skills/<skill-name>" ~/.claude/skills/<skill-name>
```

## 已收录的 skills

| 名称 | 说明 |
|------|------|
| [`ai-coding-collaboration`](skills/ai-coding-collaboration) | AI 辅助开发的协作清单。10 个开发阶段，每阶段标出"人必须干"的事，防止把判断力外包给 AI。 |

## License

MIT
