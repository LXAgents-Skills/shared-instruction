---
name: 2026-12-04 Skill Repository Conversion
description: Task record for converting this repository from a Rust MCP server into a Claude Code skill plugin, fixing its skills to agree with the agents-memory skill, and releasing 6.0.7.
tags:
  - agents/history
  - area/plugin
date: 2026-12-04
related:
  - "[[open-work]]"
---

# 2026-12-04 Skill Repository Conversion

## Summary

Replaces the Rust MCP server that served `content/` one tool per file with the Claude Code plugin `lxagents-shared-instruction`, which ships one Agent Skill per former tool under `skills/{name}/SKILL.md` and is its own marketplace. The skills that prescribed another agent-doc layout are changed to agree with the `agents-memory` skill of `LXAgents-Skills/memory`, which owns `AGENTS.md` and `.agents/**`. This entry is the task record: task 1 creates it, and each later task appends its own section in the same commit as its work.

## Tasks

| # | Task | Branch | PR |
|---|------|--------|----|
| 1 | Record the plan and the minimal memory skeleton | `plan/skill-repo` | |
| 2 | Remove the Rust server and Docker; move `content/` to `skills/`; add `.claude-plugin/` and `scripts/validate.sh` | `refactor/skill-repo` | |
| 3 | Change the published skills so none conflicts with the agents-memory skill | `fix/memory-conflicts` | |
| 4 | Convert `AGENTS.md` and `.agents/` to the memory layout; rewrite `README.md` and `wiki/` for a skill repository | `docs/agents-memory` | |
| 5 | Release 6.0.7 | `release/6.0.7` | |

Depends on `LXAgents-Skills/memory` merging first, because it ships the `agents-memory` skill this work defers to.

## Task Entries

### Task 1 — plan/skill-repo

- Added this record, `.agents/history/history-index.md`, and `.agents/state/open-work.md` in the memory layout.
- Left every other `.agents/` file unchanged; task 4 converts them.
- Next: task 2 removes the server and moves `content/` to `skills/`.

### Task 2 — refactor/skill-repo

- Moved each of the 48 files under `content/` to `skills/{name}/SKILL.md` with `git mv`. The skill name is the old tool id without its `lxagents_skills_shared_instruction_` prefix, in kebab-case (`skills/github/api.md` became `github-api`). Each `description` now carries the trigger condition that `content/automation.md` gave the tool.
- Deleted `content/automation.md`, the Rust server (`src/`, `tests/`, `Cargo.toml`, `Cargo.lock`), `Dockerfile`, and `.dockerignore`. Dropped the build-output rules from `.gitignore`; `/.agents/plans/` stays ignored.
- Added `.claude-plugin/plugin.json` (version stays `6.0.6` until the release task), `.claude-plugin/marketplace.json`, and `scripts/validate.sh`.
- Added frontmatter to two legacy task files under `.agents/memory/tasks/` so `scripts/validate.sh` passes; task 4 converts them.
- `scripts/validate.sh`: `OK: 48 skill(s) valid`. `claude plugin validate .`: passed, with an icon warning and the README install-line advice.
- Left for task 4: `AGENTS.md`, `.agents/`, `README.md`, and `wiki/` still describe the server.
