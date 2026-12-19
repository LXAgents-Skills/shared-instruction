---
name: Skill Text Copies
description: The places outside skills/ that reproduce skill names or descriptions, and the same-commit obligation to keep them in step.
tags:
  - agents/domain
  - area/plugin
related:
  - "[[skill-publishing]]"
source-paths:
  - wiki/reference/skills.md
  - README.md
  - .claude-plugin/
updated: 2026-12-04
---

# Skill Text Copies

`skills/` is the source, but three files outside it repeat parts of it, and `skills/auto/SKILL.md` repeats every skill's description inside it. A skill change that misses one ships a contradiction.

## The copies

| File | What it reproduces |
|---|---|
| `wiki/reference/skills.md` | Every skill name, grouped by subject, with a one-line purpose. |
| `README.md` | The skill groups and the skill count. |
| `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` | The plugin `description`, which names the subjects the skills cover. |

## Rules and Invariants

- Adding, renaming, or removing a skill updates every file in the table in the same commit.
- Changing a skill's subject so that its one-line purpose is wrong updates `wiki/reference/skills.md` in the same commit.
- Before committing a change under `skills/`, search for the skill name outside `skills/`:
  ```bash
  grep -rn '{skill-name}' --exclude-dir=skills --exclude-dir=.git .
  ```
  History entries under `.agents/history/` are records of the past and are not copies.
- `skills/auto/SKILL.md` carries each skill's description word for word, plus its title, trigger, and untrigger. `scripts/validate.sh` fails when it misses a skill or a description differs.
- Do not add a new copy. Code or docs that need skill text name the skill instead.
