# 设计审查 · sund.site

- 对象：https://sund.site （首页 / `/posts/` / `/posts/2026/how-to-build-taste/` / `/friends/`）
- 仓库：`stevedsun/stevedsun.github.io`，基线 commit `70292295`
- 方法：Chrome 147 headless，视口 1440×1000、1100×900、390×844，亮色 + 暗色；所有数值都是 `getComputedStyle` / `getBoundingClientRect` 实测，不是目测
- 结论：底子对（暖纸底、720 单栏、衬线标题、ASCII 日出）。问题集中在「做了但没接上」的样式、「没有状态」和几处 UA 默认样式泄漏
- 优先级：P0 会直接影响可读/可用，P1 一致性，P2 打磨。每条给出「现象 → 机制 → 改法」

---

## P0

### 1. 文章页侧栏目录的样式从未生效，实际渲染成原生圆点列表

**现象（实测 1440 宽）**

- `.toc` 是 fixed 元素：`left: 1080`、宽 `288`、高 `601`、`top: 199`
- 内部 `ul` 的 `list-style-type: disc`、`padding-left: 25.2px`，链接 18px、`#5C5750`，13 条，无 hover 态、无当前小节高亮
- 第一个条目是「目录」自己
- 1100 宽时 `width: calc((90vw - 720px) / 2)` = `135px`，中文标题折 3 行
- ≤800px 时 `display: none`，长文（这篇 `scrollHeight` 14256px）在手机上没有任何目录

**机制**

- `layouts/_default/single.html:110-112` 输出 `<div class="toc">{{ .TableOfContents }}</div>`；Hugo 的 `.TableOfContents` 渲染结果是 `<nav id="TableOfContents">`，**没有任何 class**
- 样式在 `layouts/partials/style.html:387-453`，选择器全部是 `.toc-nav …`（透明文字 → hover 才出字、`::before` 小横条、`.active` 变 `--accent`），**对不上 DOM**，等于死代码
- `.active` 也没人加：全仓 grep 不到 `IntersectionObserver` 或任何 TOC 滚动监听
- 目录重复：正文里手写了 `## 目录` + 纯文本列表（如 `content/posts/2026/how-to-build-taste.md:24` 起），Hugo 的 TOC 又把 `## 目录` 自身收进去 → 第一条自引用

**改法（推荐 A）**

- A：`single.html` 里包一层 `<div class="toc-nav">{{ .TableOfContents }}</div>`，让现有样式生效；同时删掉译文正文里手写的「目录」小节（或改 shortcode 排除）；补一个 ~20 行的 IntersectionObserver 给当前 `h2/h3` 对应链接加 `.active`
- B：不要侧栏，只保留正文里的目录（把它改成带锚点的列表）
- 二选一，别两套目录并存
- 不分 A/B：给 ≤800px 一个文首折叠目录（`<details><summary>目录</summary>…`），长文手机端必须有导航
- 若选 A：侧栏只在 ≥1280px 显示，1200px 以下改用文首目录，避免 992–1100px 之间 135px 宽的折行地狱

### 2. 一页两个 h1，文章标题和站名一样大；日期对比度不达标

**现象**

- 文章页两个 `<h1>`：站名「Steve Sun」与文章标题，都是 32px / line-height 1.25 / Charter / `#2A2722`，层级完全打平
- 日期是单独的 `<p><i><time>2026-09-26</time></i></p>`：14px、`#8C8780`、斜体
- `#8C8780` 在 `#FAF8F3` 上对比度 **3.36:1**（AA 小字阈值 4.5:1）

**机制**

- 站名的 h1 来自主题 `layouts/partials/header.html`（本地没有这个 partial，走 go module）
- 文章 h1 在 `layouts/_default/single.html:4`
- 日期颜色是 `--text-color-tertiary`，`style.html:29`

**改法**

- 本地覆写 `layouts/partials/header.html`：站名不做 `h1`，用 `<a class="site-title">`，22px，字重 600；每页只有一个 h1 = 文章标题
- 文章 h1 提到 40–44px（`clamp(2.25rem, 5vw, 2.75rem)`）
- 日期 + 标签 +（译文）原文/作者/声明 合成一行/一块 meta，13–15px、`--text-color-secondary`（6.74:1），不再各自成段
- 译文正文里用 `<blockquote>` 装「原文/作者/声明」（`how-to-build-taste.md:16`）在语义上是元信息不是引用，会被样式当成引用块渲染。可在译文 frontmatter 加 `via`/`translator-note` 字段，由模板渲染成 meta 行；正文 blockquote 只留给真正的引用

### 3. `/posts/` 的搜索框是浏览器默认样式

**现象（实测）**

- `2px inset rgb(118,118,118)` 边框、纯白底、圆角 0、字号 14px、尺寸 189×22，放在暖色纸面中间
- 只有 `<input>`，没有 `<label>` / `aria-label`
- 搜不到时只把计数改成「共 0 篇」，没有空态说明

**机制**

- `layouts/_default/list.html:10`：`<input id="search-input" type="text" placeholder="…" style="margin-top: 16px" />`，无 class、无对应 CSS

**改法**

- 加 `.search-input` 样式：`background: var(--bg-color-secondary)`，`border: 1px solid var(--border-color)` 或只留一条 1px 下边线，`border-radius: 6px`，`padding: 8px 12px`，`font-size: 16px`，宽 260–320px 或 `width: 100%`
- 加 `aria-label="搜索文章"`；`:focus-visible` 用 `--accent` 描边
- 空结果给一句「没有匹配的文章」，不要只显示 0

### 4. 分享卡片的描述被 ASCII 字符画污染

**现象**

- 线上首页 `og:description` 开头是 ` .. . : : . . .. . .. . . . : .: : .: …`（ASCII 日出的字符），真正的描述被挤在后面
- 微信 / Telegram / X 的卡片会直接显示这堆符号

**机制**

- `layouts/partials/custom_head.html:41-43`：`$desc = .Description`，为空则取 `.Summary`
- `content/_index.md` 的 frontmatter 只有 `title`，没有 `description` → `.Summary` 把首页的 `{{< ascii-sunrise >}}` plainify 进了描述

**改法**

- `content/_index.md` 加 `description: "拆解复杂问题，聊聊软件设计品味，探索工程实践。"`（英文版同步）
- 兜底也修：`custom_head.html` 和 `seo_tags.html` 的 `$desc` 兜底分支加 `| replaceRE "[^\\p{Han}\\p{Latin}0-9，。、；：？！「」（）,.!?:;()\[\] ]" ""` 之后再 `truncate 140`

---

## P1

### 5. 亮色与暗色的链接语意不一致

- `style.html:133-142`：链接用 `var(--link-color)` + `dashed` 下划线（`--border-color-strong`）
- 亮色下 `--link-color` = `#2A2722`（跟正文同色，只靠虚线区分）；暗色下 = `#C9A66B`（琥珀），于是暗色长文里满屏金色，而亮色下链接几乎看不出来
- 改：两套都让 `--link-color` = `--text-color-primary`，靠下划线表达可点；`:hover` 时 `color: var(--accent)`、`text-decoration: solid`。这样明暗一致，琥珀只做强调

### 6. 键盘焦点不可见

- `style.html` 全文只有 499–501 行有 `outline`（图片放大 label）
- 实测 `nav a` 聚焦后 `outline: rgb(92,87,80) none 3px`，`outline-style: none`
- 改：全局 `a:focus-visible, button:focus-visible, summary:focus-visible, input:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; border-radius: 2px; }`

### 7. 对比度账

| token | 亮色 | 暗色 | 用途 |
|---|---|---|---|
| primary | 14.0:1 | 14.0:1 | 正文，OK |
| secondary `#5C5750` | 6.74:1 | 8.42:1 | 导航、次要文字，OK |
| tertiary `#8C8780` | **3.36:1** | **4.17:1**（`#807A72`） | 页脚、列表日期、文内日期 —— 不达标 |
| accent `#C9A66B` | **2.16:1** | 7.72:1 | 只可用于描边/装饰（blockquote 左条现在就对了），不可做小字 |

- 改：`--text-color-tertiary` 亮色调到 `#6E6A63` 左右（≈5.2:1），暗色调到 `#9A938A`（≈6:1）
- 页脚字号 15.3px 用 secondary 更稳

### 8. 手机端 ASCII 日出缩成 7px

- `layouts/shortcodes/ascii-sunrise.html:37-39`：`@media (max-width: 600px) { .ascii-sunrise { font-size: 7px } }`
- 实测桌面 13px → 511×299；手机 7px → 280×161，太阳和海面的细节已经糊掉，只剩轮廓
- 改：另写一份 ≤40 列的窄版字符画，用 media query 或 `<pre class="ascii-sunrise ascii-sunrise--narrow">` 切换；不要靠缩字号

### 9. 图片无障碍

- 译文正文统一 `![](url)` 开头，头图 `alt=""`，`figure>figcaption` 渲染出空的 `<figcaption></figcaption>`（实测 DOM 存在）
- 改：render hook 里空 figcaption 不输出；头图给 `alt`（内容描述）或对纯装饰图用 `aria-hidden="true"`

### 10. 导航没有当前页状态

- `layouts/partials/nav.html` 只有三个 `<a>`，无当前页判断；实测三页里导航都是 `#5C5750`、`font-weight: 400`
- 改：模板里给当前 section 加 `aria-current="page"`，样式用 `color: var(--text-color-primary)` + `font-weight: 500`（不要用下划线，跟正文链接区分开）

---

## P2

### 11. 纸纹与「纯色底」

- `layouts/partials/custom_body.html:2` 注入 `#paper-texture`，`style.html:80` 起是 SVG `fractalNoise` 平铺，`opacity: 0.06`（暗色 0.08）、`mix-blend-mode: multiply`
- 在 `#FAF8F3` 大面积浅底上会显灰、脏屏更明显
- 改：移除，或 opacity ≤ 0.02

### 12. 字体：四族从 Google 拉，国内根本拿不到

- `layouts/partials/custom_head.html:4-8` 请求 Source Serif 4 / Noto Serif SC / Inter / Noto Sans SC
- 实测该 CSS 响应 **243KB（gzip）**，内含 854 条 woff2 子集 URL；国内网络访问不了 fonts.googleapis.com / gstatic，中文读者实际用的是系统字体
- `--font-primary` 把 `Charter` 排第一，而 Charter 只有 macOS 自带 → Mac 与 Win/Linux 的标题字形不是同一个
- 改（选一）：
  - A（推荐）：中文交系统字体（`'PingFang SC', 'Noto Sans SC', 'Microsoft YaHei'`），西文自托管 Inter + Source Serif 4 的 latin 子集（各约 50KB），去掉 Google Fonts 链接
  - B：自托管按字子集化的中文（`pyftsubset` 常用 3500 字 + 文章实际用字），CI 里生成
- ⚠️ 与 `AGENTS.md` 的「Typography — intentionally split serif/sans」一节冲突（那边要求两个 family 必须留在同一个 Google Fonts link 里）。这一条先别动，等迪哥拍板

### 13. 首页三句自述像口号

- `content/_index.md:7-9`：`- 拆解复杂问题。/ - 聊聊好的软件设计品味。/ - 探索工程实践。`——三条并列动宾短句、都带句号，信息量几乎为零
- 改：一句连贯自述（在做什么、这里会写什么、最近在搞什么），或者保留列表但每条带具体锚点（项目名 / 最近文章）

### 14. 首页顺序：最近文章排在最后

- `layouts/index.html` 渲染顺序：自述 → 个人项目 → 联系我 → 最近文章（第 3 个 h2）
- 文章是这个站的主产品，建议提到项目之前，或者首屏自述下面直接放最近 3 篇

### 15. 项目列表缺年份/状态

- `content/_index.md:13-19` 四项全是「名称 - 一句话」，没有年份、无链接箭头、无状态
- 改：加年份/状态（如 `2024 · 维护中`），hover 给箭头；不需要做成卡片

### 16. 页脚 🗺️

- `layouts/partials/footer.html:24`：`🗺️ <a href="/sitemap.xml">站点地图</a>` —— 装饰性 emoji，去掉留文字即可

---

## 怎么验收

```bash
hugo server -D            # 本地起站
```

在 Chrome 里对每页跑：

```js
// 1. 只有一个 h1，且是文章标题
[...document.querySelectorAll('h1')].map(e => e.textContent.trim())

// 2. TOC：文字颜色不透明、无 disc 圆点、当前项有 .active
const t = document.querySelector('.toc');
[getComputedStyle(t.querySelector('a')).color,
 getComputedStyle(t.querySelector('ul')).listStyleType,
 !!t.querySelector('a.active')]

// 3. 焦点可见
(() => { const a = document.querySelector('nav a'); a.focus();
         return getComputedStyle(a).outlineStyle; })()   // 期望 solid

// 4. 对比度（填实际颜色）
// #8C8780 → #6E6A63 应 ≥ 4.5:1
// 5. 视口 1100 与 390 各看一次：document.documentElement.scrollWidth === innerWidth
```

清单：

- [ ] 每页恰好一个 h1；文章标题 ≥ 40px；站名 22px
- [ ] 正文页只存在一套目录，且 1440 下可读、1100 下不折行、≤800 有折叠目录
- [ ] `/posts/` 搜索框在亮/暗两套配色里都不出现 UA 默认边框/白底
- [ ] `og:description` 不含 ASCII 字符（用 `curl -s https://… | grep og:description` 复查）
- [ ] 亮色/暗色的链接态一致
- [ ] 键盘 Tab 走一遍全站，焦点始终可见
- [ ] tertiary 文字对比度 ≥ 4.5:1（亮暗都是）
- [ ] 手机 390px：`scrollWidth === innerWidth`，ASCII 不是 7px 硬缩
- [ ] `alt` 不为空或图片标 `aria-hidden`；空的 `figcaption` 不输出
