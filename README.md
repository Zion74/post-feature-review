# Post-Feature Review Skill（开发复盘）

一个 Windsurf workflow skill，用于在 AI 辅助开发完成后进行费曼学习法复盘。

## 问题

用 AI 写代码很爽，但写完就忘 —— 代码是 AI 写的，不是你脑中的知识。Mentor code review 时一问三不知。

## 方案

功能开发完成后，AI 用费曼学习法引导你复盘：
1. **整体理解** — 先鸟瞰全局，一句话说清楚改了什么
2. **模块理解** — 每个文件的角色、它们怎么配合
3. **关键决策与 bug** — 为什么这样做、bug 根因是什么
4. **测试思维训练** — 先自己想可能出什么问题，再设计测试方案
5. **AI 使用与 Prompt 复盘** — 反思怎么和 AI 协作、怎么写更好的 prompt
6. **模拟 mentor 提问** — 像真实 code review 一样被提问

核心原则：
- 从高到低（架构 → 模块 → 细节），不上来就聊变量名
- 善用比喻和实际例子帮助理解
- 开发者必须**用自己的话**回答，拒绝复读机

## 安装

### Windsurf

将 `post-feature-review.md` 复制到项目的 `.windsurf/workflows/` 目录：

```bash
mkdir -p .windsurf/workflows
cp post-feature-review.md .windsurf/workflows/
```

然后在对话中使用 `/post-feature-review` 触发。

### 其他 AI IDE

将 `post-feature-review.md` 的内容添加到你的 AI 规则文件（如 `AGENTS.md`、`.cursorrules` 等）中即可。

## 在 AGENTS.md 中引用

在项目 `AGENTS.md` 中加一句即可：

```markdown
## Post-feature review（开发复盘）

使用 AI 辅助完成功能开发后，**必须**用费曼学习法进行开发复盘，用自己的话讲解改动，确保真正理解而非"AI写完就忘"。

- 完整流程：使用 `/post-feature-review` 触发
```

## License

MIT
