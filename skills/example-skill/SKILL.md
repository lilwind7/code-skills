---
name: example-skill
description: 模板示例，复制这个目录开始写自己的 skill。description 要写清楚"什么时候用"，Claude 靠它判断是否触发。
---

# example-skill

这是一个最小化的 skill 模板，演示文件结构和写法。

## 触发时机

在 frontmatter 的 `description` 里描述"什么场景应该用这个 skill"。写得越具体，Claude 越能在对的时候触发。

参考写法：
- ❌ "帮助写代码" — 太泛
- ✅ "Use when reviewing Go code for concurrency bugs, before merging PRs" — 具体场景 + 时机

## 内容结构

skill body（也就是这部分）是 Claude 读取后会执行的"指令"。常见模式：

1. **背景/原则**：这个 skill 解决什么问题、依据什么原则
2. **步骤清单**：按顺序要做的事
3. **示例**：好/坏案例对比
4. **注意事项**：边界条件、常见陷阱

## 进阶

- 子目录可放参考资料（references/）、脚本（scripts/）、模板（templates/）
- 在 SKILL.md 里用相对路径引用：`参见 references/foo.md`
- Claude 只会自动加载 SKILL.md，其他文件需要在 SKILL.md 里明确指引读取

## 删除这个示例

写好你自己的第一个 skill 之后，可以删掉 `skills/example-skill/` 目录。
