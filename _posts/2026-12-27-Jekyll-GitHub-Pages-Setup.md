---
layout:     post
title:      Jekyll 本地预览搭建与端到端发布记录
subtitle:   2026-12-27 每日更新 · 从克隆仓库到线上可见
date:       2026-12-27
author:     allenli007
header-img: img/post-bg-github-cup.jpg
catalog: true
tags:
    - Jekyll
    - GitHub Pages
    - 每日更新
---

> 今天把一个 fork 来的 GitHub Pages 博客工程，从克隆、原理分析、本地环境搭建、自动刷新验证，一路打通到 commit / push / 线上生效，完整跑了一遍端到端流程。这篇博文本身就是这条链路的最终产物。

## 一、目标与背景

工程地址：`https://github.com/allenli007/allenli007.github.io`（fork 自 `qiubaiying/qiubaiying.github.io`），线上站点为 `https://allenli007.github.io/`。

今天的目标分三步递进：

1. 把仓库clone到本地，分析它是如何不靠自建服务器就直接发布成网站的；
2. 在本机装好 Jekyll，能本地预览、改文件自动刷新；
3. 新建内容 → 提交 → 推送 → 线上可访问，验证整个端到端发布链路。

## 二、原理：为什么仓库名决定网址

这是一个典型的 **GitHub Pages 用户站点（User Site）**。核心规则只有一条：当仓库名恰好等于 `<用户名>.github.io` 时，GitHub 自动把它当作用户站点，从 `master` 分支根目录构建并发布到 `https://<用户名>.github.io/`。

| 要素 | 本工程的值 | 作用 |
|---|---|---|
| 仓库名 | `allenli007.github.io` | 与用户名一致 → 自动启用 Pages |
| 发布分支 | `master` 根目录 | 用户站点默认构建来源 |
| 自定义域名 | 无 `CNAME` | 直接使用 `*.github.io` 默认域名 |
| HTTPS | 平台自动提供 | 含 `Strict-Transport-Security` |

这跟「是不是 fork」无关，真正决定网址的是仓库名。

源码并不是纯 HTML，而是 **Jekyll 静态站点生成器**的源文件。每次 `git push` 后，GitHub 服务端自动执行 `jekyll build`：

- **YAML Front Matter + Liquid 模板**：如 {% raw %}`{% for post in paginator.posts %}`、`{{ post.title }}`{% endraw %}，构建时替换为真实 HTML；
- **布局继承**：`index.html` → `_layouts/page.html` → `_layouts/default.html`，拼装 `head` / `nav` / `footer`；
- **文章转换**：`_posts/*.md` 经 kramdown 转 HTML、rouge 做代码高亮，按 `permalink: pretty` 生成 `/YYYY/MM/DD/<标题>/` 路径；
- **输出与分发**：生成纯静态 `_site/`，由 Fastly CDN 对外分发，`_site` 在 `.gitignore` 中，不入库。

`_config.yml` 里的 `url` / `baseurl`、`paginate: 10` + `jekyll-paginate`、`markdown: kramdown`、`highlighter: rouge`、`exclude` 等配置，都是为这套构建服务。至于 `.travis.yml` 和 `Gruntfile.js` / `package.json`，属于本地开发与 CI 校验的遗留，线上发布并不依赖它们。

## 三、本地环境搭建

本机原本没有 Ruby / Jekyll，采用**便携版安装，不改动系统环境**的思路：

| 组件 | 版本 / 位置 | 说明 |
|---|---|---|
| Ruby | 3.3.10 便携版 | `C:/Users/Administrator/.jekyll-setup/rubyinstaller-3.3.10-1-x64` |
| Jekyll | 3.10.0 | 匹配 GitHub Pages 的 Jekyll 3 语法 |
| 配套 gem | `jekyll-paginate`、`kramdown-parser-gfm`、预编译 `nokogiri` | 支持分页与 GFM 输入 |
| MSYS2 | 官方 base 包解压 | `C:/Users/Administrator/.jekyll-setup/msys64`，与 Ruby 同级被自动识别 |
| 编译工具链 | ucrt64 gcc / make | `pacman -Syu` + `ridk install 3`，清华镜像源 |
| 原生扩展 | `eventmachine`、`http_parser.rb`、`wdm` | 支撑 LiveReload 与高效文件监听 |

`jekyll build` 成功生成 `_site/`，本地预览跑通。

## 四、自动刷新验证

新建一篇测试文章 `_posts/2026-12-27-Jekyll自动刷新测试.md`，沿用现有文章的 front matter 格式，内含标题、列表、代码块和表格，用于检验 Markdown 渲染。

启动命令：

```bash
export PATH="/c/Users/Administrator/.jekyll-setup/rubyinstaller-3.3.10-1-x64/bin:/c/Users/Administrator/.jekyll-setup/msys64/ucrt64/bin:/c/Users/Administrator/.jekyll-setup/msys64/usr/bin:$PATH"
export MSYSTEM=UCRT64
cd "G:/workbuddy_project/allenli007_github_io"
jekyll serve --host 127.0.0.1 --port 4000 --watch --livereload
```

验证结果：

| 检查项 | 结果 |
|---|---|
| 自动重新生成 | `Regenerating: 1 file(s) changed ... done in 0.14s` ✅ |
| 生成页面 | `_site/2026/12/27/Jekyll自动刷新测试/index.html` ✅ |
| 文章访问 | `http://127.0.0.1:4000/2026/12/27/Jekyll自动刷新测试/` → HTTP 200 ✅ |
| 首页列表 | 同步出现新文章 ✅ |
| LiveReload | 注入 `livereload.js`（端口 35729），保存即自动刷新 ✅ |

完整 10 项测试整理成了 `Jekyll本地预览测试报告.html`，并已作为静态文件一并发布到线上。

## 五、端到端发布链路

把测试报告提交并推送：

```bash
git add "Jekyll本地预览测试报告.html"
git commit -m "Add Jekyll local preview test report"
git push origin master
```

HTTPS push 因凭据问题卡住超时，添加 SSH key 后认证通过（`Hi allenli007!`），将 origin 切换为 `git@github.com:allenli007/allenli007.github.io.git`，一次推送成功。

稍等片刻，GitHub Pages 完成重建：

- 线上 `https://allenli007.github.io/Jekyll本地预览测试报告.html` → HTTP 200
- 文件字节数与本地完全一致，标题与关键内容均正确
- 主页 `Last-Modified` 更新为本次构建时间

至此，**本地改文件 → commit → SSH push → GitHub Jekyll 自动构建 → CDN 分发 → 线上可见** 的全链路打通。

## 六、过程中踩过的坑

1. **缺 MSYS2**：RubyInstaller 便携版安装原生扩展 gem 时强制检查 MSYS2。最初用占位 gemspec 绕过（仅 `--no-watch` 预览），后解压官方 MSYS2 base 包 + 编译工具链，真正编译安装 `eventmachine` / `http_parser.rb`，自动刷新才生效。
2. **MSYS2 安装器静默失败**：NSIS 安装器的 `/S` 参数在本机反复弹窗，改用官方 `msys2-base-*.tar.xz` 直接解压，更干净。
3. **pacman 源 404**：base 包自带的数据库版本过期，且 mingw 源路径不带 `$arch`；改为清华源对应路径后 `pacman -Syu` 解决。
4. **PATH 格式**：Git Bash 下 PATH 必须用 `/c/...` 的 POSIX 格式，`C:/...` 会导致找不到 `jekyll`。
5. **Jekyll 3 参数差异**：`jekyll serve` 默认关闭 livereload，无需 `--no-livereload` 参数。

## 七、小结

一条命令即可在本地预览，改完内容 push 到 `master` 即可自动发布到 `https://allenli007.github.io/`，无需服务器、无需手动构建、无需 CI。这篇每日更新博文，正是这套流程跑通后的第一份正式产出。

以后每天只需把当日进展写成 `_posts/YYYY-MM-DD-<标题>.md`，commit & push，网站就会自动多一篇新文章。
