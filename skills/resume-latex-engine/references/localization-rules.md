# Strict Linguistic Localization Rules (PT-BR vs EN-US)

When generating Portuguese (`PT-BR`) resumes or profiles, **never leak English structural terms**. Only canonical technology names, protocols, and universally adopted engineering concepts (e.g., `Java`, `Spring Boot`, `Apache Kafka`, `AWS`, `Docker`, `Kubernetes`, `TDD`, `DDD`, `Clean Architecture`, `CI/CD`, `RESTful APIs`, `HL7 FHIR`) remain in English.

## Mandatory Localization Table (PT-BR)

| Element / Section | ❌ Forbidden in PT-BR | ✅ Mandatory in PT-BR |
| :--- | :--- | :--- |
| **Section 1** | `PROFILE` / `SUMMARY` | `PERFIL PROFISSIONAL` or `RESUMO PROFISSIONAL` |
| **Section 2** | `TECHNOLOGIES` / `SKILLS` | `TECNOLOGIAS` or `COMPETÊNCIAS TÉCNICAS` |
| **Section 3** | `PROFESSIONAL EXPERIENCE` | `EXPERIÊNCIA PROFISSIONAL` |
| **Section 4** | `EDUCATION` | `FORMAÇÃO ACADÊMICA` |
| **Section 5 (optional)** | `LANGUAGES` / `CERTIFICATIONS` | `IDIOMAS` / `CERTIFICAÇÕES` |
| **Ongoing Date** | `10/2024 - Present` | `10/2024 – Presente` |
| **Durations** | `7 months`, `2 years`, `1 year 6 months` | `7 meses`, `2 anos`, `1 ano e 6 meses` |
| **Role Titles** | `Software Developer`, `Internship` | `Desenvolvedor de Software`, `Estágio` |
| **Work Mode** | `Remote, Brazil` | `Remoto, Brasil` |
| **Contractor Context** | `Contractor to <Client>` | `Prestador de serviços para <Cliente>` |
| **Degrees** | `Bachelor's Degree in Computer Science` | `Bacharelado em Ciência da Computação` |
| **Country** | `Brazil` | `Brasil` |
| **Verbal Voice** | `Desenvolveu`, `Liderou`, `Implementou` *(3rd person)* | `Desenvolvi`, `Liderei`, `Implementei`, `Arquitetei`, `Otimizei`, `Decompus` *(1st person active)* |

## EN-US Engineering Conventions

- **Section Titles:** `PROFESSIONAL SUMMARY`, `TECHNICAL SKILLS`, `PROFESSIONAL EXPERIENCE`, `EDUCATION`.
- **Voice:** Implied first-person active verbs (*Architected, Built, Designed, Engineered, Led, Migrated, Reduced*). Never use pronouns (`I`, `my`, `me`) on an English resume.
- **Domain Context for International Recruiters:** When citing regional institutions or regulatory agencies unfamiliar outside Brazil, include a brief parenthetical equivalent on first mention (e.g., *"National Health Surveillance Agency (Brazilian FDA equivalent)"*).
- **Date Format:** Consistent `MM/YYYY – MM/YYYY` or `MM/YYYY – Present` with en-dash (`–` in HTML/MD, `--` in LaTeX).
