# JSONL Reader & Parser

A single standalone HTML file that reads, parses, and visualizes JSONL files — handles 1M+ lines with streaming parsing and virtual scrolling.

[Live Demo](https://vipulsehgal.com/projects/jsonlreader/) | [GitHub](https://github.com/sehgal-vip/jsonl-reader)

## Features

- **Dual input** — Drag-and-drop file upload (streaming for large files) or paste raw JSONL
- **Three views** — Table (virtual scrolling), Tree (record navigator), Raw (syntax-highlighted)
- **Search & filter** — Full-text and field-specific (`field:value`) filtering, debounced
- **Sort** — Click column headers to sort ascending/descending
- **Pagination** — Configurable page size (100 / 500 / 1,000 / 5,000)
- **Validation** — Line-by-line JSON validation with error highlighting
- **Field statistics** — Type distributions, null counts, min/max, unique values
- **Export** — CSV, JSON, or JSONL (respects current filters)
- **Theme toggle** — Light and dark themes with localStorage persistence
- **Performance** — Web Worker parsing, virtual scrolling, chunked file reading, Blob exports

## Usage

Open `jsonl-reader.html` in any modern browser. No build tools or server required.

## Hosting

Drop the file on any static host (GitHub Pages, Netlify, Vercel) or serve it directly.

## Tech

- Zero dependencies (Google Fonts only for typography)
- Single HTML file — all CSS and JS inlined
- Works in Chrome, Firefox, Safari, and Edge
