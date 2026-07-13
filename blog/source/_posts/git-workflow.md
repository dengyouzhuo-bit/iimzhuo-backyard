---
title: "🔧 Git 工作流最佳实践"
date: 2026-07-08
tags: [工具, Git]
---

Git 是现代软件开发的必备技能。从个人项目到团队协作，一套清晰的工作流能大幅提升效率和代码质量。

## 个人项目：简单高效

个人开发不需要复杂的多人协作流程，但保留一条干净的主分支仍然很重要：

- `main` 分支始终保持可运行状态
- 新功能在 `feature/xxx` 分支开发，完成后 merge
- 使用 `git rebase -i` 整理提交历史再合并

```bash
# 个人项目的典型操作流
git checkout -b feature/add-nav
# ... 开发中 ...
git add .
git commit -m "feat: add responsive navigation"
git checkout main
git merge feature/add-nav
git branch -d feature/add-nav
```

## 团队协作：分支模型

常用的分支策略有 **Git Flow** 和 **GitHub Flow**：

### GitHub Flow（推荐大多数团队）

- 只有一条长期分支 `main`
- 任何改动从 `main` 拉出短分支
- 完成后发 Pull Request，经过 Review 后合并
- 合并后立即部署

### Git Flow（适合有版本发布周期的项目）

- `main` — 生产代码
- `develop` — 开发主线
- `feature/*` — 功能分支
- `release/*` — 发布准备
- `hotfix/*` — 紧急修复

## Commit Message 规范

采用 **Conventional Commits** 格式，让提交历史一目了然：

```
<type>(<scope>): <subject>

feat(auth): add JWT token refresh
fix(list): correct pagination offset
docs(readme): update setup guide
refactor(utils): extract date formatter
```

常用前缀：`feat`、`fix`、`docs`、`style`、`refactor`、`test`、`chore`。

## 几个实用技巧

- `git stash` — 暂存未完成的改动，临时切分支
- `git cherry-pick` — 把某个提交"摘"到当前分支
- `git reflog` — 找回误删的提交，救命稻草
- `git bisect` — 二分法定位引入 bug 的提交

{% blockquote %}
好的 Git 习惯，从规范每一次 commit 开始 💪
{% endblockquote %}
