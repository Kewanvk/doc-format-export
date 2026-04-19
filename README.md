# doc-format-export

**Status: Draft v0.1 (pre-alpha, not tested in production)**

一个把 markdown / 结构化内容一键生成为出版物级 HTML 和 PDF 的 Claude Code skill。

自带两套 CSS，交替用不腻：

- **Notion 暖白**：白/暖白交替背景、12px 圆角、低语级边框、暖米色点评框。适合长文、研究报告、深度分析。
- **Vercel 极简黑白**：纯黑白灰、box-shadow 当边框、黑底白字点评。适合技术文档、产品说明、对外交付物。

打印防断层规则（标题不落单、卡片不拆页、表格不跨页、孤行保护）已经写进 CSS 的 `@media print`，生成 PDF 时不用再手动调。

---

## 它解决什么问题

Claude 输出 markdown 够快，但从 markdown 到一份拿得出手的 HTML/PDF，中间要填太多细节：字体、留白、打印页边距、页码、哪些东西不能在翻页时被劈开。每次重新写一遍都在浪费时间，而且效果不稳定。

这个 skill 把所有这些细节固化成两套可复用的 CSS + 一套清晰的 HTML 骨架 + 一段 puppeteer 导出脚本，Claude 生成文档时按约定的 class 名组织结构就够了。

---

## 安装

把仓库 clone 到你的 skills 目录：

```bash
git clone https://github.com/Kewanvk/doc-format-export.git ~/.claude/skills/doc-format-export
```

Claude Code 会自动识别带 frontmatter 的 `SKILL.md`。之后在对话里说：

> "用 doc-format-export 把这份分析做成 HTML + PDF"

skill 会按六步工作流跑完。也可以让它只导出 PDF（HTML 已存在的情况下）。

### 其他 CLI（Codex / Cursor / Cline 等）

`SKILL.md` 是纯 markdown，把它作为 system prompt 或参考文档塞进去就行。两份 CSS 在 `templates/`，按需 read 进来嵌入 HTML 的 `<style>` 标签。

---

## 依赖

- Node.js
- puppeteer：`npm i puppeteer`
- Chrome 或 Chromium（macOS 默认路径已在 SKILL.md 里写好；Linux / Windows 自行调整 `executablePath`，或省略该参数让 puppeteer 用自带的 Chromium）

---

## 使用

### 生成 HTML + PDF

1. 告诉 Claude 你要处理的内容和风格（不指定就默认 Notion）
2. Claude 会读 `templates/{风格}.css`，按 SKILL.md 里的 HTML 骨架生成文档，样式内嵌
3. 跑 puppeteer 脚本导出 PDF，页码自动加在底部

### 只导出 PDF

HTML 已经写好，直接跳到 Step 3。脚本在 SKILL.md 里。

### 风格切换

同一份文档同时有两种风格，适合对比挑。也可以按场合分：对内报告用 Notion 暖，对外交付用 Vercel 冷。

---

## 仓库结构

```
doc-format-export/
├── SKILL.md              # skill 正文，Claude Code 自动加载的入口
├── templates/
│   ├── notion.css        # Notion 暖白风格
│   └── vercel.css        # Vercel 极简黑白风格
├── README.md
├── LICENSE               # MIT
└── .gitignore
```

---

## 为什么两套风格

单一风格看多了会腻。两套差异足够大的风格交替用，同一个人的文档也能保持视觉节奏。

按可万自己的用法：同一次对话内只用一种，下一次换另一种。

---

## 当前状态

**v0.1 pre-alpha**。skill 本体在可万自己的机器上跑顺了，但还没在别人的环境里验证过。如果你试了发现问题，欢迎开 issue。

不保证接下来的 API 稳定性，CSS 和 HTML 骨架可能还会调整。

---

## License

MIT — 见 [LICENSE](LICENSE)。
