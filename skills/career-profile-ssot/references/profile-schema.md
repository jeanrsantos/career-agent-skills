# Canonical `data/profile.json` Schema Reference

This document defines the bilingual Single Source of Truth (SSoT) structure consumed by all skills in `career-agent-skills`.

## Top-Level Sections

| Key | Type | Required | Purpose |
| :--- | :--- | :--- | :--- |
| `personal` | Object | Yes | Name, contact info, localized location, and public profile URLs. |
| `targeting` | Object | Yes | Target seniority, target roles (`_pt` / `_en`), primary stack, and differentiator stack. |
| `summary` | Object | Yes | Concise executive summary paragraphs (`summary_pt`, `summary_en`) grounded in verified facts. |
| `tech_categories` | Array | Yes | Grouped technology lines for resume rendering (each with `label_pt`, `label_en`, `items_pt`, `items_en`). |
| `experiences` | Array | Yes | Reverse-chronological career history with bilingual titles, periods, contexts, and tagged achievements. |
| `education` | Array | Yes | Degrees and technical programs with bilingual institution and degree names. |
| `certifications` | Array | No | Optional certifications with issuer and year. |
| `languages` | Array | No | Spoken languages with proficiency levels (`_pt` / `_en`). |

## Experience Entry Schema

Each object inside `experiences` should follow this structure:

```json
{
  "id": "unique_snake_case_slug",
  "company": "Company Name",
  "client_context_pt": "Optional contractor or business unit context (PT-BR)",
  "client_context_en": "Optional contractor or business unit context (EN-US)",
  "role_pt": "Engenheiro de Software Sênior",
  "role_en": "Senior Software Engineer",
  "period_pt": "10/2024 – Presente",
  "period_en": "10/2024 – Present",
  "duration_pt": "1 ano e 6 meses",
  "duration_en": "1 year 6 months",
  "location_pt": "Remoto, Brasil",
  "location_en": "Remote, Brazil",
  "stack": ["Java 21", "Spring Boot", "Apache Kafka", "PostgreSQL", "AWS"],
  "linkedin_top_skills": ["Java", "Spring Boot", "Apache Kafka", "Microservices", "AWS"],
  "achievements": [
    {
      "category_pt": "Migração de Dados em Larga Escala",
      "category_en": "Large-Scale Data Migration",
      "text_pt": "Projetei e implementei uma API multi-threaded para migrar 2 milhões de registros, reduzindo o tempo de processamento em 65% com zero perda de dados.",
      "text_en": "Designed and implemented a multi-threaded migration API for 2M records, reducing execution runtime by 65% with zero data loss.",
      "keywords": ["Java", "Multi-threading", "Data Migration", "High Volume", "Resilience"]
    }
  ]
}
```

## Cross-Language Audit Checklist

Run this checklist every time `data/profile.json` is created or updated:

- [ ] **Date Symmetry:** Every `period_pt` and `period_en` references the exact same start and end month/year.
- [ ] **No Structural English Leakage in PT-BR:** Check `period_pt`, `duration_pt`, `location_pt`, `role_pt`, `degree_pt`, and `client_context_pt` for leaked words (`Present`, `months`, `years`, `Brazil`, `Remote`, `Bachelor's`, `Contractor`).
- [ ] **Metric Consistency:** Every numeric figure (%, TB, req/s, team size, latency, cost) matches identically between `text_pt` and `text_en`.
- [ ] **First-Person Active Voice (PT-BR):** Every `text_pt` uses strong 1st-person active verbs (*Projetei, Desenvolvi, Arquitetei, Liderei, Otimizei, Decompus*).
- [ ] **Action-Verb Opening (EN-US):** Every `text_en` starts with a strong past-tense (or present-tense if ongoing) engineering action verb (*Architected, Built, Engineered, Led, Reduced, Migrated*).
- [ ] **Verifiable Facts Only:** Zero unverified percentages or buzzwords unsupported by the user's source history.
