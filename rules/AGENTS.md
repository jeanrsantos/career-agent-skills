# Career Agent Skills — Orchestration Rules

When working in a user's personal career workspace with this plugin enabled, enforce these global invariants across all skills:

1. **Single Source of Truth First:** Treat `data/profile.json` as the canonical source of verified career facts, dates, metrics, and bilingual labels. Never invent technologies, employers, or metrics not grounded in `data/profile.json` or explicitly provided by the user.
2. **Strict Privacy Hygiene:** Never commit, print, or copy a user's personal data (phone, email, employer secrets) outside their private workspace.
3. **Composable Pipeline Order:**
   - Start with `career-profile-ssot` when ingesting raw resumes/LinkedIn PDFs or auditing bilingual discrepancies.
   - Use `resume-latex-engine` to compile base `.tex`, `.html`, and `.md` resumes from `data/profile.json`.
   - Use `linkedin-bilingual-optimizer` to generate plain-text LinkedIn copy respecting strict platform character ceilings.
   - Use `job-tailoring-and-outreach` when adapting a resume and cover email for a specific Job Description (JD).
   - Run `ptbr-career-humanizer` as a final linguistic pass on any Brazilian Portuguese output to eliminate telegraphic English-to-Portuguese syntax and AI clichés while preserving bold scannability markers.
4. **Strict Localization Boundary:** In PT-BR artifacts, never leak structural English headers, date qualifiers, or role titles (e.g., `Present`, `7 months`, `Software Developer`, `PROFILE`). Keep only canonical technology names in English.
