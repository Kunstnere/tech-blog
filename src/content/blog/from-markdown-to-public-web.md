---
title: "从 Markdown 到公网：我的 Astro 博客是如何发布到 Cloudflare Workers 的"
description: "记录个人博客从本地 Markdown 文件到公网访问的完整过程，包括 Astro 构建、GitHub 版本管理和 Cloudflare Workers 静态资源部署。"
pubDate: 2026-12-02
tags: ["Astro", "Cloudflare", "GitHub", "博客部署"]
featured: false
draft: false
---

在上一篇文章[《从零开始搭建自己的技术博客》](/blog/why-i-start-this-blog/)里，我说明了为什么要建立这个博客，以及为什么选择 Markdown、Astro、GitHub 和 Cloudflare。

但那篇文章回答的是“为什么这样选”。这一篇要回答一个更实际的问题：

**一篇写在本地文件里的 Markdown 文章，是怎样变成一个可以在公网访问的网页的？**

这篇文章会完整记录我的实际操作过程，也会写下第一次部署时遇到的问题。内容不是一份只展示成功结果的教程，而是一次可以复现、也可以排错的工程记录。

## 最终目标与技术分工

开始之前，先明确每一步由谁负责：

```text
Markdown       保存文章内容
Astro          把文章和页面模板生成静态 HTML
GitHub         保存源代码和文章，记录每次修改
Cloudflare     构建项目，并把生成结果发布到公网
```

最终得到的公开地址是：

```text
https://kunstnere-tech-blog.3213209647.workers.dev/
```

这个地址不是在我的电脑上运行出来的，而是 Cloudflare 根据 GitHub 仓库中的代码构建并托管的结果。即使我关闭电脑，访客仍然可以正常打开网站。

## 一个博客项目，不是一个文章项目

开始写博客时，最容易混淆的地方是“项目”和“文章”的关系。

整个网站只有一个项目目录：

```text
kunstnere-tech-blog/
  src/
    content/
      blog/
        why-i-start-this-blog.md
        from-markdown-to-public-web.md
    pages/
      index.astro
      blog/
  public/
    images/
  package.json
  wrangler.jsonc
```

其中：

- `kunstnere-tech-blog/` 是整个博客项目；
- `src/content/blog/` 保存所有文章；
- 每一个 `.md` 文件代表一篇文章；
- `public/images/` 用来保存文章需要的图片；
- `src/pages/` 保存首页、归档页和文章详情页等页面模板；
- `wrangler.jsonc` 告诉 Cloudflare 如何部署这个项目。

所以发布第二篇文章时，不需要在电脑上再创建一个完整的博客项目，也不需要在项目外新增一个网站文件夹。只需要在 `src/content/blog/` 里增加一个新的 Markdown 文件。

如果某篇文章图片很多，可以为它单独建立图片目录，例如：

```text
public/images/from-markdown-to-public-web/
```

文章文件仍然只有一个，图片只是正文使用的附属资源。

## 每篇文章都要填写文章信息

Astro 不会自动知道一篇文章的标题、发布时间和标签。它们需要写在 Markdown 文件顶部，这一区域叫作 frontmatter：

```markdown
---
title: "从 Markdown 到公网：我的 Astro 博客是如何发布到 Cloudflare Workers 的"
description: "记录个人博客从本地 Markdown 文件到公网访问的完整过程。"
pubDate: 2026-12-02
tags: ["Astro", "Cloudflare", "GitHub", "博客部署"]
featured: false
draft: false
---
```

这些字段会直接影响页面的生成：

- `title`：文章标题；
- `description`：首页摘要和搜索结果中的简介；
- `pubDate`：发布日期；
- `tags`：文章标签，供标签页和分类使用；
- `featured`：是否作为首页推荐内容；
- `draft`：是否为草稿。公开文章必须写成 `false`。

frontmatter 后面的内容才是文章正文。Markdown 文件本身只负责内容，页面长什么样由 Astro 模板负责。这种方式让写作和页面设计保持分离。

## 先在本地看到页面

文章写好后，不需要马上发布到公网。第一步是在本地检查内容和排版。

在 PowerShell 中进入项目目录。下面的路径需要替换成你自己保存项目的位置：

```powershell
cd "你的博客项目目录"
```

如果这是第一次运行，先安装依赖：

```powershell
npm install
```

然后启动本地开发服务器：

```powershell
npm run dev
```

Astro 默认会给出一个本地地址：

```text
http://127.0.0.1:4321/
```

这个地址只在我的电脑上有效。`127.0.0.1` 表示本机地址，其他人无法通过它访问我的博客。

本地预览主要检查四件事：

1. 新文章能否出现在首页和归档页；
2. 标题、日期和标签是否正确；
3. 代码块、列表和链接的排版是否正常；
4. 手机宽度下是否出现文字溢出或内容重叠。

确认没有问题后，在终端按 `Ctrl + C` 停止本地服务器。

## 生成可以部署的静态文件

开发服务器适合预览，但不能直接作为线上网站使用。正式部署前需要执行构建：

```powershell
npm run build
```

Astro 会读取所有文章和页面模板，把 Markdown 转换成 HTML，并把最终文件写入 `dist/` 目录：

```text
dist/
  index.html
  blog/
  tags/
  rss.xml
  sitemap.xml
```

`dist/` 才是 Cloudflare 真正需要托管的静态资源。

这里有一个很重要的区别：

- `src/content/blog/` 是我编辑的文章源文件；
- `dist/` 是根据源文件自动生成的发布结果。

修改文章时应该改 `src/` 中的 Markdown，而不是直接修改 `dist/` 中的 HTML。因为下一次构建会重新生成 `dist/`，手动修改的内容不会成为可靠的内容来源。

## 用 GitHub 保存博客源代码

网站能够在本地打开之后，下一步是把项目推送到 GitHub：

```powershell
git status
git add .
git commit -m "post: 添加第二篇文章"
git push
```

这四条命令分别完成：

1. 查看哪些文件发生了变化；
2. 把本次修改加入提交；
3. 创建一个带有说明的版本记录；
4. 把本地提交推送到 GitHub 远端仓库。

GitHub 保存的是完整博客项目，不只是最终生成的网页。这样做有两个好处：

- 所有文章仍然是可阅读、可迁移的 Markdown 文件；
- 每次修改都有版本记录，出现问题时可以定位是哪次提交造成的。

如果推送时遇到网络重置，先检查本机代理或网络连接。我的开发环境需要让 Git 显式使用代理，普通 `git push` 才能稳定完成。这类问题通常不是仓库地址写错，而是本地 Git 没有走预期的网络通道。

## 在 Cloudflare Workers 上部署静态资源

这个博客最终使用的是 Cloudflare Workers 静态资源部署。

项目中的 `wrangler.jsonc` 负责描述部署配置：

```jsonc
{
  "name": "kunstnere-tech-blog",
  "compatibility_date": "2026-11-22",
  "assets": {
    "directory": "./dist",
    "not_found_handling": "404-page"
  },
  "observability": {
    "enabled": true
  }
}
```

其中最关键的是：

- `name`：Cloudflare Worker 的名称；
- `assets.directory`：静态资源目录，这里是 `./dist`；
- `not_found_handling`：找不到页面时显示自定义 404；
- `observability`：开启运行日志，方便以后排查问题。

把 GitHub 仓库连接到 Cloudflare 后，每次推送都会触发一次新的构建和部署。也可以在本地手动执行：

```powershell
npm run deploy
```

这个命令会先执行 `npm run build`，再调用 Wrangler 上传 `dist/` 并更新 Worker。

部署成功后，Cloudflare 会提供一个 `workers.dev` 地址。此时网站已经不属于本地开发环境，而是可以由任何人通过公网访问。

## 第一次部署时遇到的几个问题

实际的部署过程并不完全顺利。这些问题值得记录下来，因为新手很容易在相同位置停住。

### 1. 把本地地址当成了公网地址

`http://127.0.0.1:4321/` 只能在当前电脑上打开。它验证的是 Astro 是否能正确生成页面，不代表网站已经发布。

真正用于分享的是 Cloudflare 返回的 `workers.dev` 地址。

### 2. Cloudflare 界面没有按预期出现 Pages 入口

最初想使用 Cloudflare Pages，但当前界面中可见的流程更偏向 Workers。最后根据项目的静态资源需求，改用 Workers 静态资源部署。

这次调整没有改变博客本身。Astro 仍然只负责生成普通静态文件，Cloudflare 负责把这些文件托管到公网。

### 3. 复制网址时多带了一个字符

本地地址、终端输出和网页链接中经常会出现反引号。复制时如果不小心把反引号也带进浏览器地址栏，网址可能变成类似下面的形式：

```text
https://example.com/blog/post-name/%60
```

`%60` 是反引号的 URL 编码，浏览器当然找不到这个页面。遇到链接突然返回 404 时，应该先检查地址末尾有没有多余的字符。

### 4. 构建日志出现警告，但部署并没有失败

Cloudflare 构建日志中可能同时出现警告和成功信息。警告需要阅读，但不能看到黄色文字就判断部署失败。

应该重点检查：

- 构建任务是否以成功结束；
- 静态资源是否上传完成；
- Worker 是否部署到最新版本；
- 首页和文章页是否真的返回 `200`。

## 上线后应该检查什么

部署完成并不等于工作结束。至少还要在浏览器里检查一遍公开地址：

- 首页能否打开；
- 新文章能否从首页进入；
- 文章详情页能否正常显示 Markdown 内容；
- 归档页和标签页是否包含新文章；
- RSS 和站点地图能否访问；
- 手机尺寸下是否出现横向滚动。

这次检查中，首页、文章、归档、关于、RSS、站点地图和 `robots.txt` 都能正常返回。只有这些入口都正常，才算真正完成了一次发布。

## 以后发布一篇新文章要做什么

经过这次搭建，发布流程已经被固定下来：

1. 在 `src/content/blog/` 新建 `.md` 文件；
2. 填写标题、简介、日期、标签和草稿状态；
3. 写正文，并在需要时把图片放进 `public/images/`；
4. 运行 `npm run dev` 检查本地排版；
5. 运行 `npm run build` 确认可以生成静态文件；
6. 提交并推送到 GitHub；
7. 等待 Cloudflare 完成自动构建和部署；
8. 打开公开网址检查结果。

这个流程没有数据库，也不需要登录后台。文章是项目中的普通文件，网站是这些文件经过构建后的结果。

## 写在最后

第一篇文章记录了我为什么建立这个博客，这一篇记录了它怎样真正上线。

从 Markdown 到公网，中间并不是一个“发布”按钮，而是一条清楚的链路：内容经过 Astro 构建，代码由 GitHub 保存，静态资源由 Cloudflare 部署。理解这条链路之后，每次发布新文章就不再需要重新搭建网站，只需要专注于写作和验证。

下一篇开始，我会把重点从博客本身转向真实的技术问题：遇到了什么现象、做了哪些判断、尝试过什么方案，以及最后留下了哪些可以复用的经验。
