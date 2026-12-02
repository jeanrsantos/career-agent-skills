# Career Agent Skills

[![Licença: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Padrão Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Standard-10b981.svg)](#-instalação)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20Ready-6366f1.svg)](#opção-2-instalar-como-plugin-no-antigravity)
[![Idiomas](https://img.shields.io/badge/Idiomas-PT--BR%20%26%20EN--US-f59e0b.svg)](README.md)

> 🇺🇸 **[Read in English (EN-US)](README.md)**

Suite open-source e modular de **Agent Skills** para engenharia de carreira de ponta a ponta com agentes de IA: auditoria bilíngue de perfil (`PT-BR` e `EN-US`), compilação de currículos clássicos ATS em LaTeX e HTML pronto para PDF, otimização de LinkedIn com limites rigorosos de caracteres, customização para vagas sem invenção de fatos e humanização de texto técnico em português brasileiro.

Construído no padrão aberto **`SKILL.md`** — compatível com **Antigravity**, **Claude Code**, **Cursor**, **OpenAI Codex**, **Gemini CLI** e qualquer agente compatível com [Agent Skills](https://agentskills.io/).

---

## Skills Incluídas

| Skill | O que faz | Principais Entregáveis |
| :--- | :--- | :--- |
| [`career-profile-ssot`](skills/career-profile-ssot/SKILL.md) | Ingere currículos e PDFs do LinkedIn, audita divergências PT-BR / EN-US e mantém uma Fonte Única de Verdade. | `data/profile.json` + Relatório de Auditoria |
| [`resume-latex-engine`](skills/resume-latex-engine/SKILL.md) | Compila currículos clássicos serifados de coluna única (ATS 100%) com localização estrita e compatibilidade Overleaf. | `resumes/base_{pt,en}.{tex,html,md}` |
| [`linkedin-bilingual-optimizer`](skills/linkedin-bilingual-optimizer/SKILL.md) | Gera Headlines de SEO, `Sobre` sóbrio, `Experiências` em texto puro (`•`) e guia de Competências dentro dos limites da plataforma. | `linkedin/{pt,en}/*` + `skills_and_settings.md` |
| [`job-tailoring-and-outreach`](skills/job-tailoring-and-outreach/SKILL.md) | Adapta conquistas verificadas para uma Job Description (zero alucinação) e redige e-mails/DMs bilíngues de candidatura. | `resumes/tailored/<slug>/*` + `outreach.md` |
| [`ptbr-career-humanizer`](skills/ptbr-career-humanizer/SKILL.md) | Elimina o estilo telegráfico traduzido do inglês (armadilha da falta de artigos) e clichês de IA preservando negritos de escaneabilidade. | Português natural de engenheiro sênior |

---

## Fluxo Ponta a Ponta

```mermaid
flowchart LR
    A["PDFs do LinkedIn<br/>e Currículos Antigos"] --> B["1. career-profile-ssot<br/>Auditoria & SSoT"]
    B --> C["data/profile.json<br/>Fonte Única de Verdade"]
    C --> D["2. resume-latex-engine<br/>.tex / .html / .md"]
    C --> E["3. linkedin-bilingual-optimizer<br/>Headline / Sobre / Experiências"]
    C --> F["4. job-tailoring-and-outreach<br/>CV Adaptado + E-mail"]
    D --> G["5. ptbr-career-humanizer<br/>Fluência Natural PT-BR"]
    E --> G
    F --> G
```

---

## Instalação

### Opção 1: CLI Universal (`npx skills`) — Antigravity, Claude Code, Cursor, Codex, Gemini CLI

Instale todas as 5 skills de uma vez:

```bash
npx skills add jeanrsantos/career-agent-skills
```

Ou instale apenas uma skill específica:

```bash
npx skills add jeanrsantos/career-agent-skills --skill resume-latex-engine
```

### Opção 2: Instalar como Plugin no Antigravity (Suite Completa + Regras Globais)

Este repositório já inclui [`plugin.json`](plugin.json) e [`rules/AGENTS.md`](rules/AGENTS.md) na raiz, permitindo carregar toda a suite como um plugin único no Antigravity:

**Instalação global (todos os workspaces):**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git ~/.gemini/config/plugins/career-agent-skills
```

**Instalação apenas no seu repositório privado de carreira:**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git .agents/plugins/career-agent-skills
```

Reinicie o Antigravity uma vez após clonar para que o novo diretório de plugin seja descoberto.

### Opção 3: Cópia Manual (Qualquer Agente)

Copie qualquer pasta de `skills/<nome-da-skill>/` para o diretório `.agents/skills/` (ou `.claude/skills/`, `.cursor/skills/`) do seu projeto.

---

## Exemplos de Prompts para Começar

Crie uma pasta privada para seus dados pessoais de carreira, coloque seus PDFs exportados do LinkedIn (opcional) e envie ao agente:

1. **Criar sua Fonte Única de Verdade (`profile.json`):**
   > *"Audite meus PDFs do LinkedIn nesta pasta, aponte inconsistências entre PT-BR e EN-US e gere o `data/profile.json`."*
2. **Compilar currículos base (LaTeX + HTML para PDF + Markdown):**
   > *"Compile meus currículos base em português e inglês usando a skill `resume-latex-engine`."*
3. **Otimizar o LinkedIn bilíngue:**
   > *"Gere meus textos de Headline, Sobre, Experiências em texto puro e guia de Top 3 Competências em PT-BR e EN-US respeitando os limites de caracteres."*
4. **Customizar para uma vaga específica (JD):**
   > *"Adapte meu currículo para esta vaga de Engenheiro Backend Sênior e escreva o e-mail de candidatura em PT-BR e EN-US: [cole a vaga]."*
5. **Revisar fluência natural em Português:**
   > *"Passe `resumes/base_pt.html` e `linkedin/pt/about.txt` pela skill `ptbr-career-humanizer` para eliminar frases telegráficas e clichês de IA."*

---

## Privacidade e Integridade

- **Zero Invenção de Fatos:** Todas as skills ancoram cada métrica e tecnologia no `data/profile.json` — o agente prioriza e reformula experiências reais em vez de inventar números ou stacks.
- **Sem Dados Pessoais Neste Repositório:** Todos os exemplos usam uma persona fictícia (`Alex Rivera`). Mantenha seu próprio `data/profile.json` e seus currículos gerados em um repositório **privado**.

---

## Contribuindo

Contribuições são muito bem-vindas! Leia o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir um Pull Request.

## Licença

Distribuído gratuitamente em código aberto sob a [Licença MIT](LICENSE).
