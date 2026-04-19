# 文档格式化与导出

将结构化内容生成为高质量 HTML 页面，并导出出版物级 PDF。

**用户指令**：$ARGUMENTS

---

## 核心原则

1. **HTML 是屏幕阅读体验**：有色彩、有圆角卡片、有大留白
2. **PDF 是出版物体验**：全白底、紧凑排版、左边线做层次、带页码
3. **样式复用不重写**：从 `~/.claude/style-templates/` 读取 CSS 模板，嵌入 HTML

---

## Step 1：确定风格

| 风格 | CSS 文件 | 适用场景 |
|---|---|---|
| **Notion**（默认） | `templates/notion.css` | 音频深度分析、长文报告、研究文档 |
| **Vercel** | `templates/vercel.css` | 技术文档、产品说明、对外交付物 |

> 安装后两份 CSS 位于 skill 目录下的 `templates/`。如果你把 skill 放在 `~/.claude/skills/doc-format-export/`，路径就是 `~/.claude/skills/doc-format-export/templates/*.css`。

如果用户没指定，默认用 Notion。

---

## Step 2：生成 HTML

### 2.1 读取 CSS

```
Read {skill 目录}/templates/{选定风格}.css
```

将完整 CSS 内容嵌入 HTML 的 `<style>` 标签中。**不要修改 CSS，不要自己写样式。**

### 2.2 HTML 结构约定

使用与 CSS 匹配的 class 名称。两套风格的 class 对照：

**Notion 风格的 HTML 骨架：**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{文档标题}</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;700&display=swap" rel="stylesheet">
<style>
  /* ← 这里粘贴 notion.css 的完整内容 */
</style>
</head>
<body>

<!-- 标题区 -->
<div class="header-section">
  <div class="container">
    <div class="subtitle">{副标题}</div>
    <h1>{主标题}</h1>
    <div class="meta">{日期 · 时长 · 方法说明}</div>
    <hr class="header-divider">
  </div>
</div>

<!-- 目录 -->
<div class="toc-section">
  <div class="container">
    <div class="toc-title">目录</div>
    <ul>
      <li><a href="#ch0">{章节标题}</a></li>
      <li class="toc-muted"><a href="#">{未收录章节}</a></li>
    </ul>
  </div>
</div>

<!-- 章节（白/暖白交替） -->
<div class="section section-white">
  <div class="container">
    <div class="section-label">CHAPTER 00</div>
    <h2>{章节标题}</h2>
    <div class="section-desc">{章节描述}</div>

    <!-- 人物卡片（如需要） -->
    <div class="person-cards">
      <div class="person-card">
        <div class="person-name">{姓名}</div>
        <div class="person-meta">{身份标签}</div>
        <p>{人物描述}</p>
      </div>
    </div>

    <!-- 高亮框 -->
    <div class="highlight-box">
      <div class="highlight-label">{标签}</div>
      <p>{内容}</p>
    </div>

    <!-- 分析卡片 -->
    <div class="analysis-card">
      <div class="card-title">{小标题}</div>
      <p>{分析正文}</p>
    </div>

    <!-- Claude 点评 -->
    <div class="claude-comment">
      <div class="claude-tag">CLAUDE · 第三方观察</div>
      <div class="claude-title">{点评标题}</div>
      <p>{点评内容}</p>
    </div>
  </div>
</div>

<div class="section section-warm">
  <!-- 下一章节，暖白背景 -->
</div>

<!-- 逐字稿（如有） -->
<div class="transcript-section">
  <div class="container">
    <h2>附录：完整逐字稿</h2>
    <div class="transcript-note">以下为原始转写，未做修改</div>
    <div class="transcript-content">
      <p>{逐字稿段落}</p>
    </div>
  </div>
</div>

<!-- 页脚 -->
<div class="footer-section">
  <div class="container">
    <hr class="footer-divider">
    <p>Claude Code 生成 · {日期}</p>
  </div>
</div>

</body>
</html>
```

**Vercel 风格的 class 差异：**

| 元素 | Notion | Vercel |
|---|---|---|
| 标题区 | `.header-section` | `.header` |
| 副标题 | `.subtitle` | `.header__subtitle` |
| 主标题 | `h1` | `.header__title` |
| meta | `.meta` | `.header__meta` |
| 目录 | `.toc-section` | `.toc` |
| 章节 | `.section` + `.section-white`/`.section-warm` | `.section`（无背景交替） |
| 章节标签 | `.section-label` | `.section__label` |
| 章节描述 | `.section-desc` | `.section__desc` |
| 人物卡片 | `.person-cards` > `.person-card` | `.card-grid` > `.card` |
| 人物名 | `.person-name` | `.card__title` |
| 人物标签 | `.person-meta` | `.card__label` |
| 分析卡片 | `.analysis-card` > `.card-title` | `.card` > `.card__title` |
| 高亮框 | `.highlight-box` > `.highlight-label` | `.highlight` > `.highlight__label` |
| Claude 点评 | `.claude-comment` > `.claude-tag` + `.claude-title` | `.claude-comment` > `.claude-comment__label` + `.claude-comment__title` |

### 2.3 文件输出位置

默认输出到当前项目目录下，例如 `./{项目名}/index.html`。具体位置由你调用 skill 时的上下文决定。

---

## Step 3：导出 PDF

### 3.1 Puppeteer 脚本

```javascript
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch({
  executablePath: '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome',
  headless: true,
  args: ['--no-sandbox']
});

const page = await browser.newPage();
await page.goto(`file://${输入HTML路径}`, { waitUntil: 'networkidle0', timeout: 30000 });

await page.pdf({
  path: 输出PDF路径,
  format: 'A4',
  margin: { top: '10mm', bottom: '14mm', left: '12mm', right: '12mm' },
  printBackground: true,
  preferCSSPageSize: false,
  displayHeaderFooter: true,
  headerTemplate: '<span></span>',
  footerTemplate: '<div style="width:100%;text-align:center;font-size:9px;color:#999;font-family:sans-serif;"><span class="pageNumber"></span> / <span class="totalPages"></span></div>'
});

await browser.close();
```

### 3.2 PDF 输出规范（已内置在 CSS @media print 中）

- **页边距**：上下 10mm，左右 12mm
- **底部留 14mm**（给页码留空间）
- **页码**：居中，`当前页 / 总页数`，9px 灰色
- **全白底**：所有彩色背景在打印时自动变白
- **层次手法**：左边竖线代替色块（绿=亮点、红=问题、紫=展望）
- **代码块**：浅灰底 + 1px 边框，和正文严格左对齐

### 3.3 防断层铁律（已内置在 CSS 中）

1. **标题和正文不分离** — h1-h4 及所有标签类元素 `break-after: avoid`
2. **卡片/区块不拆** — 分析卡片、人物卡片、高亮框、点评 `break-inside: avoid`
3. **表格不拆** — table/thead/tbody/tr `break-inside: avoid`
4. **段落不留孤行** — `orphans: 3; widows: 3`

### 3.4 PDF 文件位置

```
与 HTML 同目录，文件名 = {项目名}.pdf
```

---

## 仅导出 PDF（跳过 HTML 生成）

如果 HTML 已存在，只需要导出 PDF，直接执行 Step 3。

---

## 踩坑清单

1. **不要自己写 CSS** — 永远从 skill 的 `templates/` 目录读取，保证风格一致
2. **Notion 风格章节要交替** — 奇数章 `.section-white`，偶数章 `.section-warm`
3. **puppeteer 需要装** — `npm i puppeteer` 即可（或放在一个你常驻的工作目录里复用 node_modules）
4. **PDF 底部 margin 要 14mm 不是 10mm** — 给页码留空间
5. **代码块对齐** — 打印样式中所有代码块容器（`.pattern-prompt` 等）的 padding 归零，代码块 `width: 100%`
6. **Chrome 可执行路径因系统而异** — macOS 默认 `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`；Linux 通常 `google-chrome` 在 PATH 里就能用；或去掉 `executablePath`，让 puppeteer 用自带的 Chromium
