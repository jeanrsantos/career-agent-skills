---
name: ptbr-career-humanizer
description: >-
  Refines Brazilian Portuguese (PT-BR) resumes, LinkedIn profiles, and
  application emails to sound like natural, fluent senior engineering prose.
  Eliminates the Zero-Article Trap (telegraphic English-to-Portuguese literal
  translations), strips AI buzzwords and metric stacking, preserves bold
  scannability tags, and enforces 1st-person active voice. Use as a final
  linguistic polish pass on any PT-BR career document.
---

# Natural Brazilian Portuguese Career Copywriter (Anti-Telegraphic & Anti-AI Slop)

Use this skill as a dedicated linguistic review and refactor pass on any Brazilian Portuguese (`PT-BR`) resume, LinkedIn section, or cover email.

## Why This Skill Exists

AI-generated career copy in Portuguese consistently falls into **two opposite traps**:
1. **AI Slop / Inflation:** Overblown clichés (*"robusto"*, *"transformador"*, *"impulsionando a excelência técnica"*, *"orquestrando o ciclo de vida ponta a ponta"*).
2. **The Zero-Article Trap (Telegraphic Over-Correction):** When trying to be concise or translating English bullets literally (*"Built multi-threaded API"*, *"Led task force"*), agents drop Portuguese determiners and articles (*"Construí pipeline"*, *"Projetei API"*, *"Conduzi força-tarefa"*), producing robotic, clipped prose.

**Calibration Principle:** *Aim at the natural band, not the opposite pole.* Cut inflated adjectives, NEVER amputate essential Portuguese articles and prepositions.

## Invocation & Default Behavior

- **Slash command:** `/ptbr-career-humanizer` (or `$ptbr-career-humanizer` in Codex).
- **If invoked with a specific file path or pasted text:** Audit and refactor that exact target, showing key telegraphic/AI-slop fixes applied.
- **If invoked with no arguments:** Automatically scan the workspace for Portuguese career artifacts (`data/profile.json` `_pt` fields, `resumes/base_pt.*`, `linkedin/pt/*`, and recent `resumes/tailored/*/resume_pt.*`), report detected telegraphic phrasing or AI clichés, and apply clean in-place refactors while preserving all bold tags, metrics, and LaTeX/HTML markup.

## Mandatory Rules

### 1. Prohibit Telegraphic Syntax (Restore Determiners)
In fluent Brazilian Portuguese, **definite and indefinite articles (`o, a, os, as, um, uma`) are mandatory** before singular countable nouns in achievement predicates. Consult [anti-telegraphic-examples.md](./references/anti-telegraphic-examples.md) for full patterns:
- ❌ *"Projetei e implementei API multi-threaded..."*
- ✅ *"Projetei e implementei **uma** API multi-threaded..."*
- ❌ *"Construí pipeline distribuído para suportar..."*
- ✅ *"Construí **um** pipeline distribuído dimensionado para processar..."*
- ❌ *"Estruturei troca de dados assíncrona..."*
- ✅ *"Estruturei **a** comunicação assíncrona..."*
- ❌ *"Conduzi força-tarefa de remediação..."*
- ✅ *"Conduzi **uma** força-tarefa de remediação..."*

### 2. Strip AI Clichés & Generic Hype
Replace empty buzzwords with concrete technical verbs and verifiable engineering scope:
- ❌ *"Soluções robustas e escaláveis de ponta a ponta"* → ✅ *"Serviços tolerantes a falhas em produção"*
- ❌ *"Orquestrei a jornada de transformação digital"* → ✅ *"Conduzi a migração de 6 serviços legados para a AWS"*
- ❌ *"Apaixonado por inovação e excelência técnica"* → ✅ Delete or state concrete specialization.

### 3. Enforce 1st-Person Active Voice (PT-BR Resumes)
- ❌ Detached 3rd person: *"Desenvolveu"*, *"Liderou"*, *"Atuou no desenvolvimento de"*
- ✅ Active 1st person: *"Desenvolvi"*, *"Liderei"*, *"Projetei"*, *"Arquitetei"*, *"Otimizei"*, *"Decompus"*, *"Implementei"*

### 4. Preserve Structural Scannability (Non-Negotiable)
When refactoring resumes (`.html`, `.tex`, `.md`):
- **NEVER strip bold category tags** (`<strong>Migração de Grande Volume:</strong>`, `\textbf{Otimização de Queries:}`).
- **NEVER alter verified numbers, dates, company names, or LaTeX/HTML markup.**
- **NEVER exceed LinkedIn character ceilings** when refactoring `.txt` files.

### 5. Mandatory Read-Aloud Test
Before approving any PT-BR sentence, apply this mental gate:
> *"Would a senior Brazilian software engineer say this sentence naturally in a technical interview or architecture review?"*

If it sounds like a telegram, a translated manual, or a corporate press release, rewrite it until the cadence flows effortlessly.
