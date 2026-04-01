<div align="center">

# Markdown Diff

**Markdown 文档对比工具 | Markdown Document Diff Tool**

一个纯前端的 Markdown 文档差异对比工具，支持词级精确对比、语言过滤和 Word 修订模式风格展示。

A pure frontend Markdown document diff tool with word-level comparison, language filtering, and Word revision-style display.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[中文](#功能特性) | [English](#features)

</div>

---

## 功能特性

- **多粒度对比** — 支持按行、按段落、精确词级三种对比模式
- **Word 修订模式风格** — 修改内容以删除线+下划线的方式内联展示，直观清晰
- **语言过滤** — 可选择仅对比中文、仅对比英文或中英文都对比
- **LCS 算法** — 基于最长公共子序列算法实现精确的词级差异计算
- **智能匹配** — 基于相似度的模糊匹配，准确识别修改、新增、删除操作
- **拖拽上传** — 支持拖拽或点击上传 `.md` / `.txt` 文件
- **统计报告** — 实时显示新增、删除、修改、未变的统计数据
- **导出功能** — 支持复制结果和下载 Markdown 格式对比报告
- **零依赖** — 纯 HTML + CSS + JavaScript，无需安装任何依赖，打开即用
- **暗色主题** — 现代暗色 UI，护眼舒适

## 使用方法

1. 直接在浏览器中打开 `index.html` 即可使用
2. 上传两份 Markdown 文件（原始文件和修改文件）
3. 选择对比选项（语言过滤、对比粒度等）
4. 点击「开始对比」查看差异

也可以用示例文件快速体验：

```bash
# 使用内置的测试文件
# test_old.md → test_new.md
```

## 对比模式说明

| 模式 | 说明 |
|------|------|
| 按行 | 逐行对比，适合行级变更查看 |
| 按段落 | 按段落对比，适合文档结构分析 |
| 精确词级 | 逐词对比，高亮具体修改的文字，最精确 |

## 技术实现

- **LCS（最长公共子序列）** 算法实现词级 diff
- 中文按字符分词，英文按单词分词，兼顾两种语言
- 大文档自动分段处理，避免性能问题
- 交替删除/新增序列智能重排，使差异展示更自然

## 快速部署

无需构建，直接将 `index.html` 部署到任何静态服务器即可：

```bash
# 本地预览
python -m http.server 8080
# 或
npx serve .
```

## 许可证

[MIT License](LICENSE)

---

## Features

- **Multi-granularity comparison** — Line-level, paragraph-level, and precise word-level diff modes
- **Word revision-style display** — Inline display with strikethrough + underline, clear and intuitive
- **Language filtering** — Compare Chinese only, English only, or both
- **LCS algorithm** — Word-level diff based on Longest Common Subsequence
- **Smart matching** — Fuzzy matching based on similarity to accurately detect modifications, additions, and deletions
- **Drag & drop upload** — Drag or click to upload `.md` / `.txt` files
- **Statistics** — Real-time stats for additions, deletions, modifications, and unchanged content
- **Export** — Copy results or download diff reports in Markdown format
- **Zero dependencies** — Pure HTML + CSS + JavaScript, no installation required
- **Dark theme** — Modern dark UI for comfortable reading

## Usage

1. Open `index.html` in any modern browser
2. Upload two Markdown files (original and modified)
3. Select comparison options (language filter, granularity, etc.)
4. Click "开始对比" (Compare) to view differences

You can also try it with the included sample files:

```bash
# Use the built-in test files
# test_old.md → test_new.md
```

## Comparison Modes

| Mode | Description |
|------|-------------|
| Line | Line-by-line comparison, suitable for line-level change review |
| Paragraph | Paragraph-by-paragraph comparison, suitable for document structure analysis |
| Word | Token-level comparison with highlighted changes, the most precise mode |

## Technical Details

- **LCS (Longest Common Subsequence)** algorithm for word-level diff
- Chinese text tokenized by character, English by word — optimized for both languages
- Automatic segmentation for large documents to maintain performance
- Smart reordering of alternating add/remove sequences for natural diff display

## Quick Deploy

No build step needed — just deploy `index.html` to any static server:

```bash
# Local preview
python -m http.server 8080
# or
npx serve .
```

## License

[MIT License](LICENSE)
