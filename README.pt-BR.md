# Career Agent Skills

[![Licença: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Padrão Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md%20Standard-10b981.svg)](#-instalação)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20Ready-6366f1.svg)](#opção-2-instalar-como-plugin-no-antigravity)
[![Idiomas](https://img.shields.io/badge/Idiomas-PT--BR%20%26%20EN--US-f59e0b.svg)](README.md)

> 🇺🇸 **[Read in English (EN-US)](README.md)**

Suite open-source e modular de **Agent Skills** para engenharia de carreira de ponta a ponta com agentes de IA: auditoria bilíngue de perfil (`PT-BR` e `EN-US`), compilação de currículos clássicos ATS em LaTeX e HTML pronto para PDF, otimização de LinkedIn com limites rigorosos de caracteres, customização para vagas sem invenção de fatos e humanização de texto técnico em português brasileiro.

Construído no padrão aberto **`SKILL.md`** — compatível com **Antigravity**, **Claude Code**, **Cursor**, **OpenAI Codex**, **Gemini CLI** e qualquer agente compatível com [Agent Skills](https://agentskills.io/).

---

## Guia Rápido de Comandos (Como Invocar)

Após instalar, cada skill fica disponível diretamente como **comando com barra** (`/<nome-da-skill>` no **Antigravity**, **Claude Code** e **Cursor**; `$<nome-da-skill>` no **OpenAI Codex**) ou por ativação automática via linguagem natural:

| Comando (`/`) | Etapa | O que faz | Exemplo de uso |
| :--- | :--- | :--- | :--- |
| **`/career-profile-ssot`** | **1. Auditar e Consolidar** | Lê seus PDFs do LinkedIn e currículos antigos, audita divergências PT-BR × EN-US e cria/atualiza o `data/profile.json`. | `/career-profile-ssot` *(ou com observações)* |
| **`/ptbr-career-humanizer`** | **2. Revisar e Humanizar (PT-BR)** | Elimina o estilo telegráfico (falta de artigos) e clichês de IA, preservando 1ª pessoa ativa e negritos de escaneabilidade. | `/ptbr-career-humanizer` *(ou cite o arquivo)* |
| **`/resume-latex-engine`** | **3A. Compilar Currículos** | Compila currículos clássicos ATS em `.tex` (Overleaf), `.html` (PDF A4) e `.md` em PT-BR e EN-US. | `/resume-latex-engine` |
| **`/linkedin-bilingual-optimizer`** | **3B. Gerar LinkedIn** | Gera 3 opções de Headline, `Sobre` sóbrio, `Experiências` em texto puro (`•`) e guia de SEO/Competências dentro dos limites. | `/linkedin-bilingual-optimizer` |
| **`/job-tailoring-and-outreach`** | **4. Adaptar para Vaga** | Analisa uma vaga (JD), reordena conquistas reais (zero alucinação), gera CV adaptado e redige e-mails/DMs de candidatura. | `/job-tailoring-and-outreach [cole a vaga]` |

---

## Fluxo de Trabalho Passo a Passo (Dos Arquivos Brutos à Candidatura)

```mermaid
flowchart TD
    S0["Passo 0: Criar sua pasta privada<br/>Coloque PDFs do LinkedIn e currículos antigos na raiz ou em inputs/"]
    S1["Passo 1: /career-profile-ssot<br/>Audita divergências (PT-BR x EN-US) e gera data/profile.json"]
    S2["Passo 2: /ptbr-career-humanizer<br/>Revisa fluência natural em PT-BR e remove clichês de IA"]
    S3A["Passo 3A: /resume-latex-engine<br/>Compila resumes/base_{pt,en}.{tex,html,md}"]
    S3B["Passo 3B: /linkedin-bilingual-optimizer<br/>Gera Headline, Sobre, Experiências e Skills do LinkedIn"]
    S4["Passo 4: /job-tailoring-and-outreach<br/>Cole qualquer vaga -> CV customizado + E-mail bilíngue"]

    S0 --> S1
    S1 --> S2
    S2 --> S3A
    S2 --> S3B
    S3A --> S4
    S3B --> S4
```

### Passo 0 — Prepare sua pasta privada de carreira
Crie uma pasta **privada** na sua máquina (nunca suba dados pessoais em um repositório público) e coloque seus arquivos atuais na raiz da pasta ou em uma subpasta `inputs/`:

```text
meu-curriculo/
├── LINKEDIN_PTBR.pdf        # Exportado do LinkedIn (Mais -> Salvar como PDF)
├── LINKEDIN_EN.pdf          # Opcional: PDF do perfil secundário em Inglês
└── curriculo_antigo.pdf     # Opcional: currículo anterior ou anotações
```

*(Não tem PDF pronto? Você também pode começar do zero colando seu histórico direto no chat.)*

---

### Passo 1 — Auditar os dados e criar sua Fonte Única de Verdade
Execute:
```text
/career-profile-ssot
```
**O que acontece:**
1. O agente lê automaticamente os arquivos na pasta (`inputs/` e raiz).
2. Ele entrega um **Relatório de Auditoria Bilíngue e de Posicionamento** apontando:
   - Datas, durações ou períodos divergentes entre PT-BR e EN-US.
   - Métricas que aparecem em um idioma, mas ficaram vagas ou ausentes no outro.
   - Descrições genéricas de tarefas que escondem seu real impacto técnico ou escopo sênior.
3. Após você responder eventuais dúvidas, o agente gera o **`data/profile.json`** consolidado — a Fonte Única de Verdade usada por todas as outras skills.

---

### Passo 2 — Aplicar revisão de fluência em Português *(Recomendado para PT-BR)*
Execute:
```text
/ptbr-career-humanizer
```
*(Você pode rodar logo após gerar o `data/profile.json` e também como passe final de polimento depois de compilar currículos ou gerar textos do LinkedIn.)*

**O que acontece:**
- Corrige frases telegráficas traduzidas do inglês restaurando artigos naturais (*"Projetei **uma** API..."*, *"Construí **um** pipeline..."*).
- Remove clichês de IA (*"robusto"*, *"transformador"*, *"orquestrando o ciclo de vida ponta a ponta"*).
- Garante 1ª pessoa ativa (*Projetei, Liderei, Arquitetei*) e **preserva os negritos de escaneabilidade** (`<strong>` / `\textbf`) e todas as métricas reais.

---

### Passo 3A — Compilar o currículo em múltiplos formatos (ATS 100%)
Execute:
```text
/resume-latex-engine
```
*(Ou filtre o idioma/formato, por exemplo: `/resume-latex-engine apenas PT-BR`)*

**Arquivos gerados:**
- `resumes/base_pt.tex`, `resumes/base_pt.html`, `resumes/base_pt.md`
- `resumes/base_en.tex`, `resumes/base_en.html`, `resumes/base_en.md`

**Como exportar para PDF:**
- **Pelo navegador (instantâneo):** Abra `resumes/base_pt.html` ou `resumes/base_en.html` no Chrome/Edge/Brave → clique em **"Salvar como PDF (A4)"** (`Ctrl + P`) → papel **A4**, desmarque **Cabeçalhos e rodapés** e salve.
- **Via LaTeX:** Suba `resumes/base_pt.tex` ou `resumes/base_en.tex` direto no [Overleaf](https://www.overleaf.com/) ou compile localmente com `pdflatex`.

---

### Passo 3B — Gerar todas as seções do LinkedIn bilíngue
Execute:
```text
/linkedin-bilingual-optimizer
```

**Arquivos gerados (com contagem de caracteres validada automaticamente):**
- `linkedin/{pt,en}/headline.md` — **3 opções estratégicas de Título (Headline)** com contagem exata (`<= 220` caracteres).
- `linkedin/{pt,en}/about.txt` — Seção **Sobre** em texto puro pronta para copiar e colar, com escopo de engenharia sóbrio (`<= 2.600` caracteres; alvo `1.600–2.350`).
- `linkedin/{pt,en}/experiences.txt` — **Experiências** em texto puro com marcadores Unicode (`•`), sem Markdown quebrado e calibradas por cargo (`<= 2.000` caracteres).
- `linkedin/skills_and_settings.md` — **Guia de SEO no LinkedIn Recruiter**: Top 3 competências fixadas, lista categorizada de até 50 competências e as 5 competências exatas para vincular a cada experiência.

**Como aplicar:** Copie e cole os blocos `.txt` diretamente no seu perfil principal e no perfil de idioma secundário (*Adicionar perfil em outro idioma*) do LinkedIn.

---

### Passo 4 — Customizar sob demanda para qualquer vaga aberta
Sempre que encontrar uma vaga interessante, execute:
```text
/job-tailoring-and-outreach [cole a descrição da vaga, empresa e contato do recrutador se houver]
```

**O que acontece:**
1. Extrai as palavras-chave obrigatórias do ATS e faz uma **Análise de Aderência e Gaps** honesta contra seu `data/profile.json` (**zero invenção de fatos**).
2. Cria uma pasta isolada `resumes/tailored/<empresa-vaga>/` com versões `.tex`, `.html` e `.md` reordenadas para a vaga (sem alterar seus currículos base).
3. Gera `resumes/tailored/<empresa-vaga>/outreach.md` com **e-mail de candidatura** pronto (PT-BR e EN-US) e **mensagem curta de abordagem no LinkedIn**.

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

**Instalação global (disponível em todos os workspaces):**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git ~/.gemini/config/plugins/career-agent-skills
```

**Instalação apenas no seu workspace privado de carreira:**
```bash
git clone https://github.com/jeanrsantos/career-agent-skills.git .agents/plugins/career-agent-skills
```

Reinicie o Antigravity uma vez após clonar para que o plugin e os comandos `/` sejam carregados.

### Opção 3: Cópia Manual (Qualquer Agente)

Copie qualquer pasta de `skills/<nome-da-skill>/` para o diretório `.agents/skills/` (ou `.claude/skills/`, `.cursor/skills/`) do seu projeto.

---

## Estrutura do Repositório

```text
career-agent-skills/
├── plugin.json                                     # Manifesto de Plugin do Antigravity
├── rules/
│   └── AGENTS.md                                   # Regras globais de orquestração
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

## Privacidade e Integridade

- **Zero Invenção de Fatos:** Todas as skills ancoram cada métrica e tecnologia no `data/profile.json` — o agente prioriza e reformula conquistas reais em vez de inventar números ou stacks.
- **Sem Dados Pessoais Neste Repositório:** Todos os exemplos usam uma persona fictícia (`Alex Rivera`). Mantenha sempre seu próprio `data/profile.json` e seus currículos gerados em uma pasta ou repositório **privado**.

---

## Contribuindo

Contribuições são muito bem-vindas! Leia o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir um Pull Request.

## Licença

Distribuído gratuitamente em código aberto sob a [Licença MIT](LICENSE).
