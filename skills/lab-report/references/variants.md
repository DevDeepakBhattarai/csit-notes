# The Three Synchronized Variants

Generate all three self-contained HTML files in `<Semester>/<Subject>/`:

- `<CourseCode>_<Subject>_Lab_Report_Writing.html`
- `<CourseCode>_<Subject>_Lab_Report_Printable.html`
- `<CourseCode>_<Subject>_Lab_Report_Output_Only.html`

All three share:
- `@page { size: A4; margin: 0; }` with `210mm x 297mm` sheets, `10mm` outer padding, `2px solid #1d1d1d` inner border, and `6mm` inner padding.
- Top-right format switcher linking all three files and shared `localStorage` state for `Name`, `Roll Number`, `Section`, and `Dark Output` theme.
- Crisp Light and Dark Windows terminal styling (`C:\<student_slug>\<subject>\<exe>` for C/C++, `Command Prompt - ...` for Java/CLI).

---

## 1. Writing Copy (`_Writing.html`)

Two tabs:
- **Handwriting Sheets (Print)** (default):
  - Fresh bordered A4 sheet per experiment.
  - Clean experiment title only (`<h2>Implementation of ...</h2>`) — no `Lab X:` prefix, no `Objective:` line, no horizontal divider line, no corner tag.
  - Italic `Theory:` + blank space (`~24mm * scale`).
  - Italic `Source Code (<Lang>):` + generous blank space (`codeLines * 6.3mm * scale`, default `1.35x` for big handwriting, options `0.85x / 1.05x / 1.35x / 1.65x`).
  - Bottom-anchored `Output:` terminal (spilling blank space onto continuation bordered pages if needed).
  - Toggles: `Ruled Lines`, `Dark Output`, `Index Page`.
- **Copy / Write From** (`.no-print`):
  - Dark reference cards with minimal theory, copyable seeded source code, and terminal preview.

## 2. Full Printable (`_Printable.html`)

- Bordered **Index** page (`Lab No.`, `Experiment`, `Lang`, `Date`, `Signature`) with Student Name/Roll/Section strip.
- Experiment pages with clean experiment title (no `Lab X:`, no `Objective:`, no divider line), 1-2 sentence theory box, line-paginated source code, and terminal output.
- Toggles: `Dark Output`, `Page Footer`.

## 3. Output Only (`_Output_Only.html`)

- Pure cut-and-paste terminal output boxes ONLY — no titles, no lab numbers, no language tags above the terminals.
- Grid items use `align-self: start` so compact terminals keep their natural height.
- Controls: `Layout` (`2-Column Compact` default / `1-Column Full Width`), `Dark Output`, `Page Border`, `Cut Guides`.

## Print Settings

**A4**, Margins **None**, **Background graphics: ON** (toggle **Dark Output** off for ink-friendly light terminals).
