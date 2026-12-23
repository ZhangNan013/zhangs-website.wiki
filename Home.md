# 网站内容维护指南

本文介绍如何修改网站上访客能看到的文字、文章、链接和页面。内容分为两类：文章和独立页面用 Markdown/YAML 维护；首页、导航、页脚等固定内容目前写在 Astro 组件中。

## 添加或修改文章

文章放在 `src/content/post/`，可按主题放入子目录。新建一个 `.md` 文件，例如 `src/content/post/misc/my-first-post.md`：

```md
---
title: '文章标题'
description: '文章摘要，会显示在文章列表和页面元信息中。'
pubDate: '2026-12-23'
updatedDate: '2026-12-23'
category: misc
---

正文从这里开始。可以使用 Markdown 标题、列表、链接、引用和代码块。
```

- `title`、`description`、`pubDate`、`updatedDate` 和 `category` 都是必填项。日期使用 `YYYY-MM-DD` 格式。
- `category` 必须对应 `src/content/category/` 中某个 YAML 文件的文件名（不含 `.yml`），例如 `misc`。
- 文件名决定文章 URL 最后一段；尽量使用简短、唯一的英文或数字文件名。文章按发布日期倒序显示。
- 修改已发布文章时，也应更新 `updatedDate`。

## 新增文章分类

在 `src/content/category/` 新建一个 `.yml` 文件，例如 `notes.yml`：

```yml
name: 随笔
description: 随笔与日常记录
sortOrder: 1000
```

`name` 是网站显示的分类名称，`description` 是分类说明，`sortOrder` 控制分类排列顺序。新分类创建后，文章 frontmatter 中使用文件名作为 `category` 值。

## 添加或修改独立页面

独立页面放在 `src/content/page/`，例如 `about.md` 对应“关于”页面。新建或编辑 `.md` 文件，使用以下必填信息：

```md
---
title: '页面标题'
description: '页面简介'
pubDate: '2026-12-23'
updatedDate: '2026-12-23'
---

页面正文。
```

修改页面内容后同步更新 `updatedDate`。例如，个人介绍页面是 `src/content/page/about.md`。

## 修改首页介绍

首页介绍文字位于 `src/components/home/HomeIntro.astro`。直接编辑其中展示给访客的文字；若要调整首页结构或布局，也在这个组件中修改。

## 添加或修改社交链接

页脚“找到我”区域的链接位于 `src/components/Footer.astro`。添加新社交平台时：

1. 在文件顶部导入对应图标（项目使用 `~icons/` 图标导入方式）。
2. 在“找到我”区域的 `<div>` 中新增链接，设置正确的 `href`、`title` 和屏幕阅读器可读的 `<span class="sr-only">` 文本。
3. 图标使用 `aria-hidden="true"`；外站链接沿用现有的 `target="_blank"` 和 `rel="noreferrer"`。

修改已有链接时，记得一起检查链接地址、提示文字和无障碍文本，避免页面显示与实际目标不一致。

## 修改导航、页脚和其他固定文字

- **顶部导航**：编辑 `src/components/Header.astro`，修改导航文字、链接或增删导航项。
- **页脚**：编辑 `src/components/Footer.astro`。社交链接、“关于本站”、友情链接、备案信息及 RSS 入口都在这里；版权年份会自动使用当前年份。
- **文章/页面模板中的固定文字**：编辑 `src/layouts/Content.astro`，例如文章末尾的版权声明。
- **页面标题及布局中的固定内容**：相应页面位于 `src/pages/`，组件位于 `src/components/`。在改动前先确认这段文字实际出现在哪个页面或组件中。

如果不确定某段文字在哪个文件，可以在仓库中搜索页面上显示的原文，再编辑对应的 `.astro`、`.md` 或 `.yml` 文件。

## 本地预览与发布

在仓库根目录运行：

```sh
bun install
bun run dev
```

根据终端输出打开本地预览地址，检查桌面和手机布局、链接及文章格式。提交前运行：

```sh
bun run build
```

构建成功后提交并推送修改，再通过 Pull Request 合并到 `main`；合并后网站会按仓库的部署工作流更新。不要把密码、私钥或其他凭据写进内容文件或提交到仓库。

## 维护本 Wiki

本页的仓库源文件是 `docs/wiki/Home.md`。在仓库中编辑并合并到 `main` 后，GitHub Actions 会自动同步 `docs/wiki/` 下的页面到 Wiki。该目录是 Wiki 的唯一来源：新增页面会同步创建，删除源文件也会删除对应 Wiki 页面。

首次启用或同步失败时，按仓库 `README.md` 的“自动同步 Wiki”说明配置 `WIKI_TOKEN`。也可以在 GitHub 仓库的 Actions 页面手动运行 **Sync Wiki** 工作流。
