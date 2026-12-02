# Career Agent Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Standard](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Standard-10b981.svg)](#-installation)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20Ready-6366f1.svg)](#option-2-install-as-an-antigravity-plugin)
[![Languages](https://img.shields.io/badge/Languages-EN--US%20%26%20PT--BR-f59e0b.svg)](README.pt-BR.md)

> 🇧🇷 **[Leia em Português (PT-BR)](README.pt-BR.md)**

Open-source, modular **Agent Skills** for end-to-end software engineering career optimization: bilingual profile auditing (`PT-BR` & `EN-US`), classic single-column LaTeX & print-ready HTML ATS resume compilation, LinkedIn SEO optimization with strict platform character ceilings, on-demand job tailoring without fabrication, and natural Brazilian Portuguese copywriting.

Built on the open **`SKILL.md`** specification — compatible with **Antigravity**, **Claude Code**, **Cursor**, **OpenAI Codex**, **Gemini CLI**, and any agent supporting [Agent Skills](https://agentskills.io/).

---

## Command Cheat Sheet (How to Invoke)

Once installed, every skill is available directly as a **slash command** (`/<skill-name>` in **Antigravity**, **Claude Code**, and **Cursor**; `$<skill-name>` in **OpenAI Codex**) or automatically via natural language:

| Slash Command | Stage | What It Does | Example Usage |
| :--- | :--- | :--- | :--- |
| **`/career-profile-ssot`** | **1. Audit & SSoT** | Scans your raw LinkedIn PDFs / old resumes, audits PT-BR × EN-US inconsistencies, and creates/updates `data/profile.json`. | `/career-profile-ssot` *(or add notes)* |
| **`/ptbr-career-humanizer`** | **2. Review & Polish (PT-BR)** | Eliminates telegraphic English-to-Portuguese phrasing (Zero-Article Trap) and AI clichés while keeping bold scannability tags. | `/ptbr-career-humanizer` *(or specify file)* |
| **`/resume-latex-engine`** | **3A. Compile Resumes** | Compiles ATS-optimized single-column serif resumes in `.tex` (Overleaf), `.html` (PDF A4 print), and `.md` in PT-BR & EN-US. | `/resume-latex-engine` |
| **`/linkedin-bilingual-optimizer`** | **3B. Generate LinkedIn** | Generates 3 Headlines, sober `About`, plain-text `Experiences` (`•`), and a Recruiter Skills map within strict char limits. | `/linkedin-bilingual-optimizer` |
| **`/job-tailoring-and-outreach`** | **4. Apply to a Job** | Analyzes a Job Description, reorders verified proof (zero fabrication), generates a tailored CV, and drafts cover emails & DMs. | `/job-tailoring-and-outreach [paste JD]` |

---

## Step-by-Step Workflow (From Raw Files to Ready Applications)

```mermaid
flowchart TD
    S0["Step 0: Create a private workspace<br/>Drop LinkedIn PDFs & old resumes in root or inputs/"]
    S1["Step 1: /career-profile-ssot<br/>Audit discrepancies (PT-BR x EN-US) & build data/profile.json"]
    S2["Step 2: /ptbr-career-humanizer<br/>Review & fix telegraphic PT-BR phrasing / AI clichés"]
    S3A["Step 3A: /resume-latex-engine<br/>Compile resumes/base_{pt,en}.{tex,html,md}"]
    S3B["Step 3B: /linkedin-bilingual-optimizer<br/>Generate Headline, About, Experiences & SEO Skills"]
    S4["Step 4: /job-tailoring-and-outreach<br/>Paste any JD -> Tailored CV + Bilingual Cover Email"]

    S0 --> S1
    S1 --> S2
    S2 --> S3A
    S2 --> S3B
    S3A --> S4
    S3B --> S4
```

### Step 0 — Prepare Your Private Career Folder
Create a **private** folder on your machine (never commit your personal data to a public repo) and drop your existing source files into the root folder or an `inputs/` subfolder:

```text
my-career-workspace/
├── LINKEDIN_PTBR.pdf        # Export from LinkedIn (More -> Save to PDF)
├── LINKEDIN_EN.pdf          # Optional: English secondary LinkedIn profile PDF
└── old_resume.pdf           # Optional: any previous resume or notes
```

*(No PDFs yet? You can also start from scratch by pasting your work history directly in chat.)*

---

### Step 1 — Audit Raw Data & Build Your Single Source of Truth
Run:
```text
/career-profile-ssot
```
**What happens:**
1. The agent scans your folder (`inputs/` and root) for PDFs, old resumes, or notes.
2. It produces a **Bilingual & Positioning Audit Report** highlighting:
   - Timeline, duration, or date mismatches between PT-BR and EN-US.
   - Metrics present in one version but missing or vague in the other.
   - Generic task bullets that hide real architectural ownership or scale.
3. After you confirm any clarifying questions, it writes a clean, verified **`data/profile.json`** — the Single Source of Truth powering all other skills.

---

### Step 2 — Review & Refine Portuguese Fluency *(Recommended for PT-BR)*
Run:
```text
/ptbr-career-humanizer
```
*(You can run this right after building `data/profile.json`, and again as a final polish pass after generating resumes or LinkedIn files.)*

**What happens:**
- Restores natural Brazilian Portuguese determiners (*"Projetei **uma** API..."*, *"Construí **um** pipeline..."*) instead of literal telegraphic English translations.
- Strips AI buzzwords (*"robusto"*, *"transformador"*, *"orquestrando ponta a ponta"*).
- Enforces 1st-person active voice (*Projetei, Liderei, Arquitetei*) and **preserves bold category tags** (`<strong>` / `\textbf`) and verified numbers.

---

### Step 3A — Compile Multi-Format ATS Resumes
Run:
```text
/resume-latex-engine
```
*(Or narrow it down: `/resume-latex-engine only EN-US`)*

**Generated files:**
- `resumes/base_pt.tex`, `resumes/base_pt.html`, `resumes/base_pt.md`
- `resumes/base_en.tex`, `resumes/base_en.html`, `resumes/base_en.md`

**How to export the PDF:**
- **Via Browser (instant):** Open `resumes/base_pt.html` or `resumes/base_en.html` in Chrome/Edge/Brave → click the **"Save as PDF (A4)"** button (`Ctrl + P`) → select **A4**, uncheck **Headers and footers**, and save.
- **Via LaTeX:** Upload `resumes/base_pt.tex` or `resumes/base_en.tex` directly to [Overleaf](https://www.overleaf.com/) or compile locally with `pdflatex`.

---

### Step 3B — Generate All Bilingual LinkedIn Sections
Run:
```text
/linkedin-bilingual-optimizer
```

**Generated files (strictly validated against LinkedIn character limits):**
- `linkedin/{pt,en}/headline.md` — **3 strategic Headline variants** with exact char counts (`<= 220` chars).
- `linkedin/{pt,en}/about.txt` — Copy-paste plain-text **About** section focused on sober engineering scope (`<= 2,600` chars; target `1,600–2,350`).
- `linkedin/{pt,en}/experiences.txt` — Plain-text **Experiences** using Unicode bullets (`•`), zero broken Markdown, calibrated per role (`<= 2,000` chars).
- `linkedin/skills_and_settings.md` — **LinkedIn Recruiter SEO guide**: Top 3 pinned skills, categorized 50-skill pool, and exact 5 skills to link to each role.

**How to apply:** Copy and paste the `.txt` blocks directly into your LinkedIn Primary Profile and Secondary Language Profile (*Add profile in another language*).

---

### Step 4 — Tailor On-Demand for Any Job Opening
Whenever you find an interesting role, run:
```text
/job-tailoring-and-outreach [paste the Job Description, company name, and recruiter contact if available]
```

**What happens:**
1. Extracts Tier 1 ATS keywords and compares them honestly against `data/profile.json` (**Fit & Gap Summary** — zero fabrication).
2. Creates an isolated folder `resumes/tailored/<company-role-slug>/` with reordered, keyword-aligned `.tex`, `.html`, and `.md` resumes (never mutating your base resumes).
3. Generates `resumes/tailored/<company-role-slug>/outreach.md` with ready-to-send **cover emails** (PT-BR & EN-US) and a **short LinkedIn recruiter DM**.

---

## Installation

### Option 1: Universal CLI (`npx skills`) — Antigravity, Claude Code, Cursor, Codex, Gemini CLI

Install all 5 skills at once:
```bash
npx skills add jeanrsantos/career-agent-skills
```

Or install a single skill:
```bash
npx skills add jeanrsantos/career-agent-skills --skill resume-latex-engine
```

### Option 2: Install as an Antigravity Plugin (Full Suite + Global Rules)

This repository includes a root [`plugin.json`](plugin.json) and [`rules/AGENTS.md`](rules/AGENTS.md) so you can load the entire suite as a single toggleable plugin in Antigravity:

**Global installation (available in all workspaces):**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git ~/.gemini/config/plugins/career-agent-skills
```

**Workspace-scoped installation (inside your private career workspace):**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git .agents/plugins/career-agent-skills
```

Restart Antigravity once after cloning so the plugin and its `/` slash commands are discovered.

### Option 3: Manual Copy (Any Agent)

Copy any folder from `skills/<skill-name>/` into your workspace's `.agents/skills/` (or `.claude/skills/`, `.cursor/skills/`) directory.

---

## Repository Structure

```text
career-agent-skills/
├── plugin.json                                     # Antigravity Plugin manifest
├── rules/
│   └── AGENTS.md                                   # Bundle-wide orchestration invariants
├── skills/
│   ├── career-profile-ssot/
│   │   ├── SKILL.md
│   │   ├── references/profile-schema.md
│   │   └── examples/profile.example.json
│   ├── resume-latex-engine/
│   │   ├── SKILL.md
│   │   ├── references/localization-rules.md
│   │   └── templates/{resume_pt.tex,resume_en.tex,resume_print.html}
│   ├── linkedin-bilingual-optimizer/
│   │   ├── SKILL.md
│   │   └── references/{character-limits-and-formatting.md,seo-skills-playbook.md}
│   ├── job-tailoring-and-outreach/
│   │   ├── SKILL.md
│   │   └── references/{ats-tailoring-protocol.md,outreach-templates.md}
│   └── ptbr-career-humanizer/
│       ├── SKILL.md
│       └── references/anti-telegraphic-examples.md
├── LICENSE
├── CONTRIBUTING.md
├── README.md
└── README.pt-BR.md
```

---

## Privacy & Ethics Design

- **Zero Fabrication Guarantee:** Every skill anchors claims strictly to `data/profile.json` — agents surface, structure, and localize verified proof rather than inventing metrics or skills.
- **No Personal Data in This Repo:** All templates and examples use fictional placeholders (`Alex Rivera`). Always keep your own `data/profile.json` and resumes in a **private** folder or private repository.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request.

## License

Released free and open-source under the [MIT License](LICENSE).
