# Contributing to Career Agent Skills

Thank you for your interest in improving `career-agent-skills`!

## Guidelines

1. **Follow the Open `SKILL.md` Standard:**
   - Every skill lives under `skills/<lowercase-kebab-name>/SKILL.md`.
   - Include valid YAML frontmatter with `name` (matching the directory name) and a clear third-person `description` explaining *what* the skill does and *when* to activate it.
   - Keep `SKILL.md` focused and concise; place bulky templates, schemas, and examples inside `references/`, `templates/`, or `examples/`.
2. **Zero Personal Data (Strict No-PII Policy):**
   - Never include real phone numbers, personal emails, residential addresses, or confidential employer information in examples, templates, or pull requests. Use clearly fictional placeholders (e.g., `Alex Rivera`, `example.com`).
3. **Zero Fabrication Philosophy:**
   - Enhancements must preserve factual integrity: skills should help users surface, structure, and localize verified achievements — never fabricate experience or metrics.
4. **Bilingual Quality (`PT-BR` & `EN-US`):**
   - Portuguese copy should follow natural Brazilian Portuguese syntax (with proper articles/determiners) and avoid structural English leaks.
   - Update both `README.md` and `README.pt-BR.md` when adding or renaming skills.

## Submitting Changes

1. Fork the repository and create a descriptive feature branch (`git checkout -b feat/add-interview-prep-skill`).
2. Validate any JSON or template files you modify.
3. Open a Pull Request describing the workflow problem solved and how you tested the skill.
