# Career Agent Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Standard](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Standard-10b981.svg)](#-installation)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20Ready-6366f1.svg)](#option-2-install-as-an-antigravity-plugin)
[![Languages](https://img.shields.io/badge/Languages-EN--US%20%26%20PT--BR-f59e0b.svg)](README.pt-BR.md)

> 🇧🇷 **[Leia em Português (PT-BR)](README.pt-BR.md)**

Open-source, modular **Agent Skills** for end-to-end software engineering career optimization: bilingual profile auditing (`PT-BR` & `EN-US`), classic single-column LaTeX & print-ready HTML ATS resume compilation, LinkedIn SEO optimization with strict platform character ceilings, on-demand job tailoring without fabrication, and natural Brazilian Portuguese copywriting.

Built on the open **`SKILL.md`** specification — compatible with **Antigravity**, **Claude Code**, **Cursor**, **OpenAI Codex**, **Gemini CLI**, and any agent supporting the [Agent Skills](https://agentskills.io/) standard.

---

## Included Skills

| Skill | Purpose | Key Outputs |
| :--- | :--- | :--- |
| [`career-profile-ssot`](skills/career-profile-ssot/SKILL.md) | Ingests resumes & LinkedIn PDFs, audits PT-BR / EN-US inconsistencies, and maintains a verified Single Source of Truth. | `data/profile.json` + Audit Report |
| [`resume-latex-engine`](skills/resume-latex-engine/SKILL.md) | Compiles high-density, ATS-parseable classic serif resumes with strict localization and Overleaf support. | `resumes/base_{pt,en}.{tex,html,md}` |
| [`linkedin-bilingual-optimizer`](skills/linkedin-bilingual-optimizer/SKILL.md) | Generates SEO Headlines, sober `About` copy, plain-text `Experiences` (`•`), and Recruiter Skills maps within hard char limits. | `linkedin/{pt,en}/*` + `skills_and_settings.md` |
| [`job-tailoring-and-outreach`](skills/job-tailoring-and-outreach/SKILL.md) | Tailors verified achievements to a Job Description (zero fabrication) and drafts bilingual application emails & DMs. | `resumes/tailored/<slug>/*` + `outreach.md` |
| [`ptbr-career-humanizer`](skills/ptbr-career-humanizer/SKILL.md) | Eliminates telegraphic English-to-Portuguese syntax (Zero-Article Trap) and AI clichés while preserving bold scannability tags. | Natural, interview-ready PT-BR prose |

---

## End-to-End Pipeline

```mermaid
flowchart LR
    A["Raw LinkedIn PDFs<br/>& Old Resumes"] --> B["1. career-profile-ssot<br/>Audit & SSoT"]
    B --> C["data/profile.json<br/>Single Source of Truth"]
    C --> D["2. resume-latex-engine<br/>.tex / .html / .md"]
    C --> E["3. linkedin-bilingual-optimizer<br/>Headlines / About / Experiences"]
    C --> F["4. job-tailoring-and-outreach<br/>Tailored CV + Cover Email"]
    D --> G["5. ptbr-career-humanizer<br/>Fluent PT-BR Polish"]
    E --> G
    F --> G
```

---

## Installation

### Option 1: Universal CLI (`npx skills`) — Works with Antigravity, Claude Code, Cursor, Codex, Gemini CLI

Install all 5 skills at once:

```bash
npx skills add jeanrsantos/career-agent-skills
```

Or install only a specific skill:

```bash
npx skills add jeanrsantos/career-agent-skills --skill resume-latex-engine
```

### Option 2: Install as an Antigravity Plugin (Full Suite + Global Rules)

This repository includes a root [`plugin.json`](plugin.json) and [`rules/AGENTS.md`](rules/AGENTS.md) so you can load the entire suite as a single toggleable plugin in Antigravity:

**Global installation (all workspaces):**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git ~/.gemini/config/plugins/career-agent-skills
```

**Workspace-scoped installation (inside your private career repository):**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git .agents/plugins/career-agent-skills
```

Restart Antigravity once after cloning so the plugin directory is discovered.

### Option 3: Manual Copy (Any Agent)

Copy any folder from `skills/<skill-name>/` into your workspace's `.agents/skills/` (or `.claude/skills/`, `.cursor/skills/`) directory.

---

## Quickstart Prompts

Create an empty private folder for your own career data, drop in your LinkedIn PDF exports (optional), and prompt your AI agent:

1. **Build your verified Single Source of Truth:**
   > *"Audit my LinkedIn PDFs in this folder, flag any discrepancies between PT-BR and EN-US, and create `data/profile.json`."*
2. **Compile base resumes (LaTeX + Print-Ready HTML + Markdown):**
   > *"Compile my base resumes in Portuguese and English using `resume-latex-engine`."*
3. **Optimize your bilingual LinkedIn profile:**
   > *"Generate my PT-BR and EN-US LinkedIn headlines, About, plain-text Experiences, and Top 3 Skills guide respecting all character limits."*
4. **Tailor for a specific Job Description:**
   > *"Tailor my resume for this Senior Backend Engineer JD and write a cover email in PT-BR and EN-US: [paste JD]."*
5. **Polish Brazilian Portuguese fluency:**
   > *"Review `resumes/base_pt.html` and `linkedin/pt/about.txt` with `ptbr-career-humanizer` to eliminate telegraphic phrasing and AI clichés."*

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

- **Zero Fabrication Guarantee:** Every skill enforces strict grounding in `data/profile.json` — agents prioritize and reframe verified proof rather than inventing metrics or tools.
- **No Personal Data in This Repo:** All templates and examples use fictional placeholders (`Alex Rivera`). Keep your own `data/profile.json` and generated resumes in a **private** repository.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request.

## License

Released free and open-source under the [MIT License](LICENSE).
