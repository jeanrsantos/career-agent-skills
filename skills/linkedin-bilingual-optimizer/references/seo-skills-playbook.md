# LinkedIn Recruiter SEO & Skills Playbook

LinkedIn Recruiter search ranks profiles heavily by matching **Headline**, **Current Role Title**, **Top 3 Pinned Skills**, and **Skills linked directly to Work Experiences**.

## 1. Top 3 Pinned Skills Strategy

Pin the 3 highest-demand search terms for the user's primary target role:
1. **Slot 1 — Primary Language / Runtime** (e.g., `Java`, `Go`, `TypeScript`, `Python`)
2. **Slot 2 — Architecture / Domain Core** (e.g., `Distributed Systems`, `Microservices`, `Spring Boot`)
3. **Slot 3 — High-Signal Infrastructure / Data** (e.g., `Amazon Web Services (AWS)`, `Apache Kafka`, `Kubernetes`, `PostgreSQL`)

> **Strategic Tip:** Keep emerging differentiators (e.g., `AI Agents`, `LLM APIs`, `RAG`) in the general 50-skill pool rather than displacing core backend search filters in the Top 3, unless the user is explicitly targeting pure AI Engineer roles.

## 2. General Skills Pool (Up to 50 Skills)

Group recommended skills in `linkedin/skills_and_settings.md` by category so the user can check them off cleanly:
- Core Languages & Frameworks
- Architecture & Messaging
- Databases, Cloud & DevOps
- AI & Modern Engineering Tooling (if verified in `profile.json`)
- Leadership & Domain Standards (e.g., Tech Lead, Code Review, Compliance/Security)

## 3. Experience-to-Skill Binding (Up to 5 per Role)

LinkedIn allows tagging up to 5 verified skills directly inside each Experience card. Always output an explicit mapping in `linkedin/skills_and_settings.md` (derived from `experiences[].linkedin_top_skills` in `data/profile.json`), prioritizing the exact technologies used in that role so Recruiter keyword filters validate real hands-on tenure.

## 4. Dual-Language Profile Alignment

Remind the user to configure LinkedIn's native **Secondary Profile Language** (*Add profile in another language*) rather than mixing Portuguese and English inside a single profile:
- Primary Profile: Match the user's primary target market (PT-BR for Brazil / EN-US for international remote).
- Secondary Profile: Populate with the matching localized `headline.md`, `about.txt`, and `experiences.txt`.
