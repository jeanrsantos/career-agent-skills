---
name: linkedin-bilingual-optimizer
description: >-
  Generates and optimizes bilingual (PT-BR & EN-US) LinkedIn profile copy from
  data/profile.json — including multi-variant SEO Headlines, sober engineering
  About sections, plain-text Experiences with Unicode bullets, and LinkedIn
  Recruiter Skills & Settings playbooks — strictly enforcing platform character
  limits. Use when creating, refreshing, or aligning Portuguese and English
  LinkedIn profiles.
---

# Bilingual LinkedIn Profile Optimizer (PT-BR & EN-US)

Use this skill to produce copy-paste-ready, SEO-calibrated LinkedIn profile content in both Portuguese (`PT-BR`) and English (`EN-US`) directly from `data/profile.json`.

## Hard Platform Constraints

Always verify exact character counts against [character-limits-and-formatting.md](./references/character-limits-and-formatting.md):

| LinkedIn Field | Hard Platform Limit | Target Safe Band |
| :--- | :--- | :--- |
| **Headline (Título)** | **220 chars** | 120 – 165 chars |
| **About (Sobre)** | **2,600 chars** | 1,600 – 2,350 chars |
| **Each Experience Description** | **2,000 chars** | 1,000 – 1,550 chars |

## Core Formatting & Tone Principles

1. **Zero Markdown in `.txt` Outputs:** LinkedIn text fields do NOT render `**bold**`, `_italics_`, or `# headings`. Emit copy-paste `.txt` files using clean plain text, short paragraphs, and Unicode bullet points (`•`).
2. **Sober Engineering Scope in `About` (Anti-Metric-Stacking):** Avoid cramming every percentage and resume metric into the `About` section. Position the `About` section around **technical scope, architectural problems solved, core stack, and target roles**, leaving detailed quantified proof for each `Experience` entry and the resume.
3. **Recruiter SEO Alignment:** Prioritize primary search keywords in the Headline, Top 3 Pinned Skills, and the first 280 characters of `About` (above LinkedIn's *"See more"* fold). See [seo-skills-playbook.md](./references/seo-skills-playbook.md).
4. **Natural Portuguese (PT-BR):** Apply `ptbr-career-humanizer` to every Portuguese file so sentences sound like a confident senior engineer speaking naturally — never telegraphic or AI-inflated.

## Invocation & Default Behavior

- **Slash command:** `/linkedin-bilingual-optimizer` (or `$linkedin-bilingual-optimizer` in Codex).
- **If invoked with no arguments:** Automatically read `data/profile.json` and generate the full bilingual suite (`linkedin/pt/*`, `linkedin/en/*`, and `linkedin/skills_and_settings.md`) with programmatic character-count verification.
- **If the user specifies a single section or language** (e.g., `/linkedin-bilingual-optimizer only About in PT-BR`), update only that target.
- **If `data/profile.json` does not exist:** Inform the user and offer to run `/career-profile-ssot` first.

## Workflow

### Step 1: Load Profile & Strategy
1. Read `data/profile.json`.
2. Identify the user's primary positioning (e.g., Senior Backend / Distributed Systems) and secondary differentiators (e.g., Tech Lead, AI Agent Engineering).

### Step 2: Generate Bilingual LinkedIn Artifacts
Create synchronized directories:
- `linkedin/pt/headline.md` & `linkedin/en/headline.md` — 3 strategic headline variants (e.g., Core Stack/Scale, Tech Lead/Architecture, Core + Differentiator), each with exact character counts (`X / 220`).
- `linkedin/pt/about.txt` & `linkedin/en/about.txt` — Plain-text copy ready to paste into LinkedIn, strictly under 2,350 chars.
- `linkedin/pt/experiences.txt` & `linkedin/en/experiences.txt` — Every role separated by clear visual headers showing role title, period, and exact character count (`[Total: ~X chars — Limit: 2,000]`), followed by plain-text context, `•` Unicode bullets, and a `Skills:` / `Competências:` footer line.
- `linkedin/skills_and_settings.md` — Actionable guide covering Top 3 Pinned Skills, up to 50 categorized profile skills, and the exact 5 skills to attach to each work experience.

### Step 3: Programmatic Verification
Before finishing, validate character counts programmatically (never guess character counts by eye):
- Verify `about.txt` length (`<= 2,600`, ideally `<= 2,350`).
- Verify every role block inside `experiences.txt` (`<= 2,000`, ideally `<= 1,650`).
- Verify zero raw Markdown syntax (`**`, `##`, `` ` ``) appears in `.txt` paste-ready files.
- Verify zero structural English leaks in `linkedin/pt/*`.
