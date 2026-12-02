# ATS Job Tailoring Protocol & Factual Integrity Rubric

## 1. Keyword Extraction Matrix

When reading a Job Description (JD), separate extracted terms into three buckets:

1. **Tier 1 — Mandatory Hard Skills (Must appear verbatim if verified):**
   - Primary languages/versions (e.g., `Java 21`, `Go`, `TypeScript`)
   - Core frameworks & infrastructure (e.g., `Spring Boot`, `Apache Kafka`, `AWS`, `PostgreSQL`, `Docker`, `Kubernetes`)
   - Exact architectural terms (`Microservices`, `Event-Driven Architecture`, `RESTful APIs`, `TDD`, `DDD`)
2. **Tier 2 — Engineering Scope & Leadership Signals:**
   - System scale, performance tuning, security/CVE remediation, code review, squad mentorship, English fluency, remote collaboration.
3. **Tier 3 — Unverified / Missing Requirements (Never fabricate):**
   - Tools the candidate has not used in `data/profile.json`. List them explicitly to the user in the Fit Summary. If the user confirms real experience, update `data/profile.json` first and then include them accurately (e.g., framing secondary proficiency honestly as *"working experience"* rather than *"deep expertise"*).

## 2. Reordering & Density Rules

- **Top-Third Rule:** Recruiters spend ~6 seconds on the top third of page 1. Ensure the **Summary**, **Technical Skills**, and the **top 3 bullets of the current role** directly echo the JD's Tier 1 keywords.
- **Keep Verified Metrics Intact:** Never round up or alter percentages, volumes, or durations from `data/profile.json`.
- **Single-Column ATS Hygiene:** Keep the exact classic single-column structure from `resume-latex-engine`. Never introduce text boxes, icons, skill bars, or multi-column skill tables that scramble ATS extraction.

## 3. Folder Naming Convention

Save every tailored application under `resumes/tailored/<company-role-slug>/`:
- Use lowercase kebab-case: e.g., `resumes/tailored/acme-senior-java-remote/`
- Keeps each application's `.tex`, `.html`, `.md`, and `outreach.md` cleanly isolated without mutating `resumes/base_*`.
