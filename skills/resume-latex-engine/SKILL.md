---
name: resume-latex-engine
description: >-
  Compiles high-density, ATS-optimized, classic single-column serif resumes from
  data/profile.json into native LaTeX (.tex), print-ready A4 HTML (.html), and
  Markdown (.md) in both Portuguese (PT-BR) and English (EN-US). Enforces strict
  linguistic localization (zero English structural leaks in PT-BR), 1st-person
  active voice in Portuguese, and Overleaf-compatible typography. Use when
  generating, updating, or exporting base resumes.
---

# Classic LaTeX & Print-Ready HTML Resume Engine

Use this skill to compile clean, single-column, ATS-parseable engineering resumes from `data/profile.json` in three synchronized formats:
- `.tex` — Native Overleaf / TeXLive source (classic Jake-style serif layout with `\pdfgentounicode=1`).
- `.html` — Pixel-accurate browser preview with `@page` A4 print rules and a floating **"Save as PDF"** button hidden via `@media print`.
- `.md` — Clean text version for fast reading, version diffs, and plain-text application portals.

## Visual & Structural Standard

All generated resumes MUST adhere to these non-negotiable engineering layout rules:
1. **Single-Column Serif Layout:** No sidebars, no skill progress bars, no profile photos, no multi-column tables that break ATS parsers (Workday, Greenhouse, Lever, Ashby, Gupy).
2. **Classic Typography:** `Source Serif 4` / `PT Serif` / `Latin Modern Roman` / `Times New Roman` (HTML) and `sourceserifpro` (LaTeX) with tight TeX kerning.
3. **2-Line Role Header Pattern:**
   - **Line 1:** `[Bold Role Title]` (left) — `[Bold Date Range & Optional Duration]` (right)
   - **Line 2:** `[Italic Company & Client/Domain Context]` (left) — `[Italic Location]` (right)
4. **Section Dividers:** Uppercase / small-caps bold titles with a solid black bottom rule (`border-bottom: 0.8pt solid #000000;` / `\titlerule`).
5. **Scannable Impact Bullets:** Classic dot bullets (`•`), justified text, starting with a **bold 2–4 word category tag** followed by a colon (`<strong>Category:</strong>` / `\textbf{Category:}`), enabling 6-second recruiter scanning.

## Invocation & Default Behavior

- **Slash command:** `/resume-latex-engine` (or `$resume-latex-engine` in Codex).
- **If invoked with no arguments:** Automatically read `data/profile.json` and compile all 6 base files (`resumes/base_pt.{tex,html,md}` and `resumes/base_en.{tex,html,md}`).
- **If the user specifies a language or format** (e.g., `/resume-latex-engine only PT-BR HTML`), generate only the requested targets.
- **If `data/profile.json` does not exist:** Inform the user and ask whether to run `/career-profile-ssot` first to audit and build the SSoT.

## Workflow

### Step 1: Load the SSoT and Templates
1. Read `data/profile.json`. If it does not exist, invoke `career-profile-ssot` first.
2. Read the strict localization table in [localization-rules.md](./references/localization-rules.md).
3. Load the matching starter templates:
   - PT-BR LaTeX: [resume_pt.tex](./templates/resume_pt.tex)
   - EN-US LaTeX: [resume_en.tex](./templates/resume_en.tex)
   - Print-ready HTML (adapt `<html lang>`, labels, and button text per language): [resume_print.html](./templates/resume_print.html)

### Step 2: Enforce Strict Localization & Voice
- **Portuguese (`base_pt.*`):**
  - Zero structural English words allowed (`PERFIL PROFISSIONAL`, `TECNOLOGIAS`, `EXPERIÊNCIA PROFISSIONAL`, `FORMAÇÃO ACADÊMICA`, `Presente`, `meses`, `anos`, `Brasil`, `Remoto`).
  - Only canonical tech identifiers stay in English (`Java`, `Spring Boot`, `Kafka`, `AWS`, `Docker`, `TDD`, `Clean Architecture`, `CI/CD`).
  - Use **1st-person active voice** (*Projetei, Desenvolvi, Arquitetei, Liderei, Implementei, Otimizei*), never detached 3rd-person (*Desenvolveu, Liderou*).
  - Apply `ptbr-career-humanizer` rules so PT-BR sentences retain natural Brazilian Portuguese determiners (*um, uma, o, a*) and never sound telegraphic.
- **English (`base_en.*`):**
  - Standard English headers (`PROFESSIONAL SUMMARY`, `TECHNICAL SKILLS`, `PROFESSIONAL EXPERIENCE`, `EDUCATION`).
  - Start every bullet with a strong action verb (*Designed, Engineered, Built, Led, Reduced, Migrated*).
  - Escape LaTeX special characters properly (`\%`, `\&`, `\_`, `\#`, `\$`) in `.tex` files!

### Step 3: Emit Synchronized Output Files
Write outputs to `resumes/`:
- `resumes/base_pt.tex`, `resumes/base_pt.html`, `resumes/base_pt.md`
- `resumes/base_en.tex`, `resumes/base_en.html`, `resumes/base_en.md`

### Step 4: Validate Compiled Artifacts
1. **LaTeX Escaping Check:** Verify no unescaped `%`, `&`, `_`, or `#` exist inside body text of `.tex` files (which break Overleaf compilation or truncate lines as comments).
2. **Localization Leak Check (PT-BR):** Scan `resumes/base_pt.*` for forbidden structural leaks (`Present`, `months`, `years`, `Brazil`, `Remote`, `Bachelor`, `Contractor`, `PROFILE`, `EXPERIENCE`, `EDUCATION`).
3. **Bold Category Tag Check:** Confirm every experience bullet preserves its bold leading category label in `.tex`, `.html`, and `.md`.
4. **Pagination Check:** Ensure `.job-entry` and `.edu-entry` keep `break-inside: avoid;` in HTML so roles do not split awkwardly across A4 page breaks.
