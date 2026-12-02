---
name: job-tailoring-and-outreach
description: >-
  Analyzes a target Job Description (JD), extracts ATS keywords and business
  priorities, selects and reorders verified achievements from data/profile.json
  without fabricating facts, compiles tailored LaTeX/HTML/Markdown resumes into
  resumes/tailored/<job-slug>/, and drafts bilingual (PT-BR & EN-US) application
  emails or recruiter outreach messages. Use when applying to a specific job
  opening.
---

# On-Demand ATS Job Tailoring & Bilingual Outreach

Use this skill whenever the user pastes or links a Job Description (JD) and wants a targeted resume + application message optimized for ATS screening (Workday, Greenhouse, Lever, Ashby, Gupy) and human engineering reviewers.

## Golden Rule: Zero Fabrication

Tailoring means **reframing, prioritizing, and surfacing relevant verified proof** — NEVER inventing skills, years of experience, or metrics.
- Every claim in the tailored resume MUST trace back to `data/profile.json` or an explicit clarification confirmed by the user in the conversation.
- If the JD requires a skill that is missing or only adjacent in `data/profile.json`, flag the gap honestly in your fit analysis and ask the user whether they have real hands-on experience with it before including it.

## Invocation & Default Behavior

- **Slash command:** `/job-tailoring-and-outreach` (or `$job-tailoring-and-outreach` in Codex).
- **If invoked with a Job Description (pasted text, file path, or URL):** Immediately read `data/profile.json`, run the Fit & Gap Analysis, compile the tailored resumes in `resumes/tailored/<company-role-slug>/`, and generate `outreach.md`.
- **If invoked with no arguments:** Ask the user to paste the Job Description (plus target language — PT-BR, EN-US, or both — and recruiter name/email if available).
- **If `data/profile.json` does not exist:** Inform the user and offer to run `/career-profile-ssot` first.

## Workflow

### Step 1: Parse the Job Description & Run Fit Analysis
Follow [ats-tailoring-protocol.md](./references/ats-tailoring-protocol.md):
1. Extract:
   - Target company, role title, contract/work model, and recruiter contact (if provided).
   - **Must-Have Technologies & Patterns** (exact ATS strings).
   - **Nice-to-Have / Differentiators**.
   - **Business Domain & Core Pain Points** (e.g., high throughput, legacy modernization, cloud cost, compliance, leadership).
2. Map JD requirements against `data/profile.json` and report a brief **Fit & Gap Summary** (Strong Matches / Adjacent Transferable Skills / Honest Gaps).

### Step 2: Tailor Content Without Losing Structure
1. **Summary:** Rewrite the 2–3 sentence executive summary to lead directly with the JD's top role title, core stack, and matching domain experience.
2. **Technical Skills:** Reorder categories and items so exact JD must-have keywords appear first (left-to-right scanning priority).
3. **Experience Bullets:**
   - Reorder bullets inside each role so the highest-correlation achievements sit at the top.
   - Trim low-relevance bullets to maintain crisp 1–2 page density.
   - Mirror the JD's canonical terminology naturally where factually accurate (e.g., `Event-Driven Architecture` vs `Mensageria Assíncrona`).
   - Preserve bold 2–4 word category tags on every bullet.
4. **Language:** Generate the tailored resume in the language requested by the JD/user (or both PT-BR and EN-US if bilingual/international). Enforce `resume-latex-engine` strict localization rules and `ptbr-career-humanizer` natural fluency for PT-BR.

### Step 3: Emit Tailored Workspace Artifacts
Create a clean slug folder `resumes/tailored/<company-role-slug>/` containing:
- `resume_pt.tex`, `resume_pt.html`, `resume_pt.md` (when PT-BR requested)
- `resume_en.tex`, `resume_en.html`, `resume_en.md` (when EN-US requested)
- `outreach.md` — Ready-to-send cover email (subject + concise body + 3–4 synergy bullets + contact footer) and optional short LinkedIn DM, following [outreach-templates.md](./references/outreach-templates.md).

### Step 4: Final Quality Gate
1. Diff tailored claims against `data/profile.json` to confirm **zero hallucinated metrics or tools**.
2. Confirm exact ATS keywords from the JD appear naturally in Summary, Technical Skills, and Experience.
3. Confirm LaTeX special characters (`\%`, `\&`, `\_`) are escaped in `.tex` files and zero English structural leaks appear in PT-BR files.
4. Remind the user how to export the PDF (open `.html` in browser → Print to PDF A4 without headers/footers, or compile `.tex` in Overleaf).
