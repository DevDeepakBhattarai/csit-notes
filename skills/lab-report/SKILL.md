---
name: lab-report
description: Build complete, minimal, print-ready B.Sc. CSIT lab report bundles (Writing Copy, Full Printable, and Output Only) with coherent Name+Roll seeded inputs, light/dark terminal outputs, real compiler verification, A4 overflow checks, and clean portal publishing. Use whenever the user mentions lab reports, lab sheets, practical assignments, semester folders, or asks to generate or recreate college lab reports from DOCX, PDF, PPTX, images, or text.
---

# CSIT Lab Report Builder

Generate a complete, three-variant HTML lab report suite from any lab sheet or course folder, with minimal prose, deterministic per-student seeded inputs and outputs, real execution verification, and clean A4 pagination.

## Core Defaults (Do Not Ask Repeatedly)

Unless the user explicitly requests only one format, always generate all **three synchronized HTML variants** in `<Semester>/<Subject>/` using course-based filenames (zero personal names):

1. `<CourseCode>_<Subject>_Lab_Report_Writing.html` — **Writing Copy** (Handwriting Sheets print tab + Copy/Write From reference tab)
2. `<CourseCode>_<Subject>_Lab_Report_Printable.html` — **Full Printable** (Index page + minimal theory + line-paginated code + outputs)
3. `<CourseCode>_<Subject>_Lab_Report_Output_Only.html` — **Output Only** (Pure cut-and-paste terminal output boxes only)

All three variants share a top-right format switcher and persist `Name`, `Roll Number`, `Section`, and `Dark/Light Output` in `localStorage`.

## Non-Negotiable Style Rules

- **Minimalism first**: Shortest functionally correct code and 1-2 sentence theory. No menus, no GUI popups, no `conio.h`/`clrscr()`/`getch()`, no unused validation, no boilerplate. Skip Algorithm unless explicitly required by the paper.
- **Clean printed headings**: Experiment title only (`<h2>Implementation of ...</h2>`). No `Lab X:` prefix, no `Objective:` sub-line, no horizontal divider line under the title, and no corner tags.
- **Clean Output Only cards**: Print ONLY the terminal output windows — no experiment titles or language labels above the terminals. Use `align-self: start` on grid items so cards do not stretch.
- **Generous Writing Copy sheets**: Bordered A4 (`2px solid #1d1d1d`), experiment title, italic `Theory:` + space for 1-2 sentences, italic `Source Code (<Lang>):` + scaled space (default `1.35x` for big handwriting, selectable `0.85x`–`1.65x`), optional `Ruled Lines` toggle, optional `Index Page` toggle, and bottom-anchored `Output:` terminal.
- **Coherent deterministic seeding**: Seed FNV-1a + Mulberry32 PRNG from `(name.trim().toLowerCase() + "|" + roll.trim().toLowerCase())` so every classmate gets distinct, domain-realistic inputs and exact JS-computed outputs.
- **Student footer in code + output**: Append a single-line print of `Name: ...` and `Roll No.: ...` (switching to `Roll No./Section: ...` when Section is given) to every program and its terminal output.
- **Anonymous hosted output**: Never hardcode any student's personal name in inputs, defaults, placeholders, links, or filenames.

## Workflow

1. **Extract & inspect source**: Read all DOCX/PDF/PPTX/images in `<Semester>/<Subject>/` (including embedded images). Cover every experiment and sub-part (even heading-only sub-labs).
2. **Build shared deterministic engine**: Follow `references/authoring-rules.md` to implement curated input pools, exact JS output computation, minimal portable source code (<75 chars/line), and student footers.
3. **Generate all 3 variants**: Follow `references/variants.md` for A4 geometry, terminal dark/light chrome, pagination, and shared controls.
4. **Verify before finishing**:
   - Extract the JS generator directly from the generated HTML, compile and execute every experiment across 3-6 `(Name, Roll, Section)` cases (`gcc -Wall -Wextra`, `g++ -Wall -Wextra`, `javac`/`java`, `python`), and assert bit-for-bit stdout equality.
   - Run `python skills/lab-report/scripts/check_pages.py <file.html>` on all 3 variants and require `OVERFLOW=none`.
   - Render screenshots of `_site/` in headless Chrome and visually inspect them.
   - Verify zero personal name hits across published HTML files.
5. **Publish**:
   - Run `python scripts/generate-pages-manifest.py` and `python scripts/build-pages-site.py`.
   - Clean up temporary files, commit, push to `main`, and watch the GitHub Pages workflow until deployment succeeds.
   - Report file paths, page counts, verification results, and print settings (**A4, Margins: None, Background graphics: ON**).
