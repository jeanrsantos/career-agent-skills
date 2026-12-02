---
name: career-profile-ssot
description: >-
  Ingests raw developer resumes, LinkedIn PDF exports, and career notes; audits
  cross-language discrepancies between Portuguese (PT-BR) and English (EN-US)
  profiles; identifies positioning bottlenecks; and builds or updates a canonical
  bilingual Single Source of Truth in data/profile.json. Use when starting a new
  career optimization workspace, importing LinkedIn/CV files, reconciling PT-BR
  and EN-US histories, or adding new roles and verified metrics.
---

# Career Profile Single Source of Truth (SSoT) & Bilingual Auditor

Use this skill to transform fragmented resumes, LinkedIn PDFs, and raw career notes into a verified, bilingual (`PT-BR` & `EN-US`) `data/profile.json` that powers all downstream resume compilation, LinkedIn optimization, and job tailoring skills.

## When to Run This Skill

- The user uploads or references LinkedIn PDF exports (PT-BR and/or EN-US), existing resumes, or raw work history notes.
- The user wants to audit inconsistencies across languages, timelines, seniority labels, or metrics.
- The user adds a new job, promotion, project, or quantified achievement that must propagate cleanly across all resumes and profiles.

## Invocation & Default Behavior

- **Slash command:** `/career-profile-ssot` (or `$career-profile-ssot` in Codex).
- **If invoked with no arguments:** Automatically scan the workspace root (and `inputs/` or `data/` if present) for LinkedIn PDF exports, existing resumes (`.pdf`, `.md`, `.tex`, `.html`, `.docx`), or an existing `data/profile.json`.
  - If source files are found, immediately ingest them and present the **Bilingual & Positioning Audit Report** before writing or updating `data/profile.json`.
  - If no source files are found, ask the user to either drop their LinkedIn PDF / old resume into the workspace or paste their work history directly in the chat.

## Workflow

### Step 1: Ingest Raw Career Artifacts
1. Read all available inputs in the user's workspace (workspace root, `inputs/`, existing `data/profile.json`, or pasted notes).
2. Extract:
   - Contact details and public links (LinkedIn, GitHub, portfolio).
   - Target seniority and roles (in both `PT-BR` and `EN-US`).
   - Core technical stack and secondary/differentiator stack (e.g., AI engineering, cloud, architecture).
   - Chronological work history: company, client/contractor context, role title, exact start/end dates, location/work mode, verified metrics, and concrete technical achievements.
   - Education, certifications, and languages.

### Step 2: Run the Bilingual & Positioning Audit
Before writing `data/profile.json`, produce a concise audit report checking:
1. **Timeline & Date Parity:** Flag overlapping dates, mismatched start/end months, or duration mismatches between PT-BR and EN-US versions.
2. **Metric Parity:** Flag achievements that have concrete numbers in one language (e.g., `"70% faster"`, `"5 TB"`, `"30% cost reduction"`) but are vague or missing in the other.
3. **Scope & Seniority Gaps:** Flag generic task lists (*"worked on APIs"*, *"fixed bugs"*) that hide architectural ownership, scale, or leadership impact.
4. **Role/Context Clarity:** Verify whether contractor/consulting relationships (e.g., working via a consultancy for a major enterprise/public agency) are framed clearly and consistently in both languages.
5. **Missing Information:** If critical metrics, dates, or stack details are ambiguous, ask the user targeted clarifying questions rather than inventing facts.

### Step 3: Build or Update `data/profile.json`
1. Follow the canonical schema documented in [profile-schema.md](./references/profile-schema.md).
2. Reference [profile.example.json](./examples/profile.example.json) for a complete, properly formatted example.
3. Ensure strict rules on data integrity:
   - **Zero Fabrication:** Never invent metrics, percentages, team sizes, or technologies. Only record facts confirmed by source documents or the user.
   - **Bilingual Keys:** Every localized field must carry explicit `_pt` and `_en` pairs so downstream compilers never have to guess translations.
   - **Category-Tagged Achievements:** Structure each experience achievement with a concise `category_pt` / `category_en` tag (e.g., `"High-Volume Migration"` / `"Migração de Grande Volume"`), a verified `impact_pt` / `impact_en` sentence, and a `keywords` array for ATS matching.

### Step 4: Validate the SSoT
1. Validate JSON syntax cleanly (e.g., run `python -m json.tool data/profile.json > /dev/null` or `node -e "JSON.parse(require('fs').readFileSync('data/profile.json','utf8'))"`).
2. Verify every experience entry has:
   - Non-empty `role_pt` and `role_en`
   - Consistent `period_pt` and `period_en`
   - Matching number of achievements across languages (or explicitly documented rationale)
   - Zero English structural leaks inside `_pt` fields (e.g., use `"Presente"` instead of `"Present"`, `"meses"` instead of `"months"`, `"Brasil"` instead of `"Brazil"`).
3. Summarize what was consolidated, what discrepancies were resolved, and recommend the next skill (`resume-latex-engine` or `linkedin-bilingual-optimizer`).
