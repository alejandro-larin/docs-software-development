# AGENTS.md

This repository contains no application code. It is the outline for a
Spanish-language software development course; all content lives in `README.md`.

## Conventions
- Course content is written in **Spanish**. Write new/changed sections in Spanish,
  matching the existing headings and structure.
- `README.md` is the product itself (the curriculum), not incidental docs. Preserve
  its heading structure and keep the top `## Índice` table of contents in sync when
  adding sections.
- README formatting quirks: headings are prefixed with emoji and inline callouts use
  GitHub admonitions (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`).
- There are no build, test, lint, or formatter commands; work here is editing prose.
- `.agents/skills/`, `.agents/.skill-lock.json`, and `skills-lock.json` are
  third-party skills installed by the OpenCode skill manager. Don't edit them or
  commit changes to them; repository work is README content only.

## Git
- Branches track course units (e.g. `main`, `1-introduction`); commit on the branch
  matching the current unit's theme/naming.
- Content commits use the `docs:` type with a Spanish subject, e.g.
  `docs: añadir temario 1 de herramientas de software`.