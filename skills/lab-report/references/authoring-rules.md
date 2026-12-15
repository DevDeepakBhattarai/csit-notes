# Authoring, Seeding, and Verification Rules

## 1. Minimalism & Literalism

- Answer what is required for each lab with the shortest functionally correct code.
- **Theory**: 1-2 sentences maximum. State what the algorithm does and its core mechanism. No history, tables, or filler.
- **Algorithm**: Omit unless the question paper explicitly demands an algorithm section.
- **Code**:
  - Hardcode the seeded inputs directly in `main()` unless interactive stdin is explicitly required.
  - Standard portable headers only (`<stdio.h>`, `<string.h>`, `<iostream>`, standard JDK/Python stdlib). Never use `conio.h`, `clrscr()`, `getch()`, `gets()`, or Swing `JOptionPane` popups.
  - Keep lines under ~75 characters so code prints cleanly at 9.6pt Consolas on A4 without wrapping.
  - Append a single-line student footer print before exit:
    - C: `printf("\nName: ...\nRoll No.: ...\n");`
    - C++: `cout << "\nName: ...\nRoll No.: ..." << endl;`
    - Java: `System.out.println("\nName: ...\nRoll No.: ...");`
    - Switch `Roll No.` to `Roll No./Section` whenever Section is entered.
    - Use `[YOUR NAME]` / `[YOUR ROLL]` when blank.

## 2. Deterministic Per-Student Seeding

- Normalize seed: `seedStr = (name.trim().toLowerCase() || "student") + "|" + (roll.trim().toLowerCase() || "00")`.
- Hash with 32-bit FNV-1a (`2166136261` basis, `* 16777619`) and feed into `mulberry32(seedInt)`.
- Display the 8-character uppercase hex seed in the toolbar (`SEED: XXXXXXXX`).
- Pick coherent, domain-appropriate inputs from curated pools (20-32 items) — never random gibberish or mathematically invalid inputs (e.g., guarantee invertible mod-26 matrices, coprime pairs, valid graph weights).
- Implement exact output computation in JS so the browser preview and printed terminal always match the seeded source code.

## 3. Mandatory Verification

1. **Compiler/runtime check**: Extract the JS engine from the generated HTML, compile/run all experiments across multiple `(Name, Roll, Section)` cases with strict flags (`gcc -Wall -Wextra`, `g++ -Wall -Wextra`, `javac`/`java`), and assert bit-for-bit stdout equality.
2. **A4 overflow check**: Run `python skills/lab-report/scripts/check_pages.py <report.html>` on all 3 variants and confirm `OVERFLOW=none`.
3. **Visual check**: Serve `_site/` locally, capture headless Chrome screenshots, and inspect them directly.
4. **Anonymity check**: Confirm zero hardcoded personal names exist in any published HTML file.
