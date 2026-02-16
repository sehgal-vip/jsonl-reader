# Prompt: Build a JSONL Reader & Parser

Build a single standalone HTML file (all HTML, CSS, and JS inlined — no build tools, no frameworks) that serves as a JSONL file reader, parser, and visualizer. The file should be git-ready and directly hostable on any static site.

## Data Input (Two Methods)

### File Upload
- A prominent drop zone at the top of the page with drag-and-drop support + a "Browse" button fallback.
- Show file name, size, and line count after loading.
- For large files (1M+ lines), use **streaming/chunked parsing** via `FileReader` + chunked `readAsText` or `ReadableStream`. Do NOT read the entire file into memory at once.
- Show a progress bar during file loading with percentage and lines-parsed count.

### Paste Raw JSONL
- A collapsible text area where the user can paste raw JSONL text.
- A "Parse" button to process the pasted content.
- Limit the paste input to a reasonable size (e.g., 50MB warning) and handle gracefully.

After data is loaded via either method, the input area should collapse and a summary bar should appear showing: total lines, valid lines, invalid lines, and detected fields.

## Display Views (Three Tabs)

Provide three switchable views via tabs: **Table**, **Tree**, and **Raw**.

### Table View
- Render parsed records as a scrollable table with columns auto-detected from the union of all keys across records.
- For **nested objects/arrays**, flatten to dot-notation column headers (e.g., `user.address.city`) up to 3 levels deep. Deeper nesting shows `{...}` or `[...]` as clickable cells that open a JSON popover/modal.
- **Virtual scrolling** is mandatory — only render visible rows + a small buffer. Do NOT render all rows to the DOM. Use `IntersectionObserver` or manual scroll-position calculation to virtualize. This is critical for 1M+ line performance.
- Fixed header row that stays visible during scroll.
- Resizable column widths (drag column borders).
- Alternating row striping for readability.
- Click any cell to see the full value in a popover (useful for truncated long strings).

### Tree View
- Shows one record at a time as an expandable/collapsible JSON tree.
- Navigation controls: record number input, previous/next buttons, first/last buttons.
- Color-coded by value type: strings (green), numbers (orange), booleans (blue), null (gray), objects/arrays (white/default).
- Expand/collapse all toggle.
- Copy single record as JSON button.

### Raw View
- Syntax-highlighted read-only text view of the JSONL content.
- Line numbers in a gutter.
- Invalid lines highlighted with a red/orange background.
- For large files, virtualize this view too — only render visible lines.

## Search & Filter

- A search bar at the top of the data area (visible in all views).
- **Full-text search:** Filters records that contain the search string in any field value. Debounced at 300ms.
- **Field-specific filter:** Optional advanced syntax like `field:value` or `user.name:john` for targeted filtering.
- Show match count: "Showing X of Y records".
- Search should work on the in-memory parsed data (for files up to ~100K lines). For 1M+ line files, search the currently loaded chunk and show a warning that results may be partial.

## Sort

- Clickable column headers in Table View to sort ascending/descending.
- Visual sort indicator (arrow icon) on the active sort column.
- Sort should handle mixed types gracefully (numbers vs strings).
- For very large datasets, sort the current working set (paginated chunk).

## Pagination

- For large files, paginate at **1,000 records per page** (configurable via a dropdown: 100 / 500 / 1,000 / 5,000).
- Page navigation: previous/next, first/last, and a page number input for direct jump.
- Show "Page X of Y" and total record count.
- Pagination applies to Table and Raw views. Tree view uses its own record navigator.

## Line-by-Line Validation

- Parse each line individually. If a line fails `JSON.parse()`, mark it as invalid.
- In the summary bar, show valid vs invalid line counts (with a clickable invalid count that filters to only invalid lines).
- In Raw View, highlight invalid lines with a red left-border and background tint.
- In Table View, invalid lines appear as a row with a red background showing the raw text and the parse error message.
- Provide a "Show only errors" toggle.

## Field Statistics Panel

- A collapsible side panel or modal accessible via a "Stats" button in the toolbar.
- For each detected field, show:
  - Field name (with dot-notation for nested fields)
  - Data type distribution (e.g., "string: 95%, number: 3%, null: 2%")
  - Null/missing count and percentage
  - Unique value count
  - Min/max for numeric fields
  - Sample values (first 5 unique values)
- Stats should be computed on the full dataset (or current chunk for very large files, with a note).
- Sortable by any stat column.

## Export

- **Export as CSV:** Flattened table with dot-notation headers. Respects current filter/search (exports only visible records).
- **Export as JSON:** Standard JSON array of the filtered records.
- **Export as JSONL:** Filtered records back as JSONL format.
- All exports trigger a file download with format: `jsonl-export-{timestamp}.csv/json/jsonl`
- For large exports, use `Blob` streaming to avoid memory issues.

## Theme Toggle

Match the Mermaid Editor's theme system exactly:
- **Light theme:** Clean, minimal — `#f8f9fa` background, `#ffffff` panels, `#e0e0e0` borders, dark text. Airy and understated.
- **Dark theme:** VS Code-inspired — `#1e1e2e` main background, `#252536` panels, `#2d2d44` borders, `#e0e0e0` text, with color-coded syntax accents. Rich and developer-friendly.
- Toggle via a sun/moon button in the toolbar.
- Persist choice in `localStorage`.
- Smooth CSS transitions (~200ms).

## Toolbar

- A clean horizontal toolbar at the top containing:
  - App title: "JSONL Reader" in a clean sans-serif font.
  - View tabs: Table | Tree | Raw (left-center).
  - Search bar (center).
  - Stats button, Export dropdown (CSV/JSON/JSONL), Theme toggle (right-aligned).
- Toolbar has a subtle bottom border and matches the active theme.

## Performance Architecture

This tool must handle 1M+ line JSONL files. The performance strategy:

1. **Streaming parse:** Use `ReadableStream` or chunked `FileReader.readAsText()` to parse the file in chunks. Never load the entire file as a single string.
2. **Indexed storage:** Store parsed records in an `Array` but only keep a working window in the DOM.
3. **Virtual scrolling:** Table and Raw views must only render visible rows + a small buffer (~20 rows above/below). Calculate row positions by scroll offset.
4. **Web Worker (recommended):** Offload parsing, searching, and stats computation to a Web Worker to keep the UI thread responsive. Post progress updates back to the main thread.
5. **Lazy stats:** Compute field statistics on-demand (when the Stats panel is opened), not on initial load.
6. **Chunked export:** Use `Blob` construction for exports to avoid creating massive strings in memory.

## Design Details

- Sans-serif font for all UI elements (`Inter` from Google Fonts, fallback to `-apple-system, system-ui, sans-serif`).
- Monospace font for Raw view and JSON values (`JetBrains Mono` from Google Fonts, fallback to `Consolas, monospace`).
- Subtle border-radius on buttons and panels (`6-8px`).
- Buttons with hover and active states, subtle transitions.
- No heavy shadows — use borders and slight background shifts for depth.
- Professional, polished, tool-like feel — consistent with the Mermaid Editor companion tool.

## Technical Constraints

- Everything in ONE `.html` file. No separate CSS or JS files.
- Load external dependencies only via CDN (Google Fonts only — no other libraries needed).
- No npm, no bundlers, no React, no frameworks.
- Should work in all modern browsers (Chrome, Firefox, Safari, Edge).
- Must handle 1M+ line files without crashing or freezing the browser tab.

## Output

Save the file as `jsonl-reader.html` in the project root.
