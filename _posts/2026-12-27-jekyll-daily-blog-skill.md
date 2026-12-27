---
layout:     post
title:      把每日发布流程封装成 Skill 并实测
subtitle:   2026-12-27 每日更新 · jekyll-daily-blog 首次端到端验证
date:       2026-12-27
author:     allenli007
header-img: img/post-bg-hacker.jpg
catalog: true
tags:
    - Jekyll
    - 每日更新
    - Skill
---

> 今天把「每日更新 → 写 md → 本地校验 → 提交推送 → 线上生效」这套流程固化成了一个可复用的 Skill，并用本篇博文做首次手动实测。

## 一、为什么要做成 Skill

前面已经跑通了从克隆仓库、分析 GitHub Pages 原理、搭建本地 Jekyll 环境，到新建博文并线上可见的完整链路。为了让以后每天发博不用重复交代工程路径、环境配置和各种踩坑经验，把这套流程封装成用户级 Skill `jekyll-daily-blog`，一句话即可触发。

## 二、Skill 包含什么

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 主流程与触发条件，含关键工程信息与避坑铁律 |
| `references/project.md` | 环境路径、配置、头图清单、端到端链路与踩坑记录 |
| `assets/post-template.md` | front matter 与正文模板 |
| `scripts/publish.sh` | 一键脚本：构建校验 → commit → SSH push → 轮询线上生效 |

其中把几条容易踩的坑都写了进去：

- 正文里出现 Liquid 语法示例（如 `{% raw %}{% for post in posts %}{% endraw %}`）必须用 `{% raw %}...{% endraw %}` 包裹，否则 Jekyll 解析报错导致线上构建失败；
- Git Bash 下 PATH 必须用 `/c/...` POSIX 格式，并设 `MSYSTEM=UCRT64`；
- origin 已切 SSH，`.workbuddy/` 不提交，模板遗留的 Liquid Warning 可忽略；
- push 后线上短暂 404 属 Pages 构建延迟，轮询等待即可。

## 三、本次实测

本篇博文即首次实测产物，验证路径为：

1. 按模板在 `_posts/` 新建本文；
2. 运行 `jekyll build` 本地校验，确认生成 `/2026/12/27/jekyll-daily-blog-skill/index.html`；
3. `git commit` 后经 SSH `git push origin master`；
4. 轮询 `https://allenli007.github.io/2026/12/27/jekyll-daily-blog-skill/` 直到返回 HTTP 200。

## 小结

如果本篇能在线上正常打开，说明 Skill 的整条端到端流程验证通过。以后只需说「把今天的更新写成 blog 发出去」，即可自动完成写稿、校验、推送与线上验证。
