# 周生辰博客

博客使用 GitHub Pages 内置的 Jekyll 构建，从 `main` 分支根目录自动发布。
站点导航包含首页、归档和分类。

## 发布文章

在 `_posts/` 下新建 Markdown 文件，文件名使用 `年-月-日-标题.md`，例如 `_posts/2026-12-23-新文章.md`：
文章 front matter 中需要填写标题和日期，分类可选。

```markdown
---
title: 新文章
date: 2026-12-23
categories: [技术]
---

在这里写正文。图片放在 `media/` 下，并使用 `/media/图片文件名` 引用。
```

提交并推送到 `main` 后，GitHub Pages 会自动构建并部署，无需手动运行构建命令。
