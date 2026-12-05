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
| 1 | Record the plan and the minimal memory skeleton | `plan/skill-repo` | #31 |
| 2 | Remove the Rust server and Docker; move `content/` to `skills/`; add `.claude-plugin/` and `scripts/validate.sh` | `refactor/skill-repo` | #32 |
| 3 | Change the published skills so none conflicts with the agents-memory skill | `fix/memory-conflicts` | #33 |
| 4 | Convert `AGENTS.md` and `.agents/` to the memory layout; rewrite `README.md` and `wiki/` for a skill repository | `docs/agents-memory` | #34 |
| 5 | Release 6.0.7 | `release/6.0.7` | #35 |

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

### Task 3 — fix/memory-conflicts

- Deleted `index-creator`, `memory-creator`, and `memory-policy`: the `agents-memory` skill owns indexes and agent memory. 45 skills remain.
- Rewrote `directories`: `AGENTS.md` and `.agents/**` belong to the `agents-memory` skill; the skill now places only `wiki/`, `wiki/logs/{Major}/{Minor}/{Patch}/`, `.agents/plans/`, and repository code.
- `plan-creator`: the task record is a history entry under `.agents/history/{YYYY}/{MM}/` plus an `open-work.md` item that the release task closes; decisions go to `.agents/decisions/{NNNN}-{slug}.md`; no memory index. `plan/{slug}` first, `release/{version}` last, merges are now squash merges in order, rebasing each branch onto the default branch, verified by a tree diff (`git diff --quiet`), aligned with owen's AGENTS_INSTRUCTION.md.
- Rewrote `skill-creator` and `mcp-server` around using an external MCP server, skill, or plugin in place, never vendoring or recording it in a repository; `skill-creator` also covers creating a skill where skills are the product.
- Removed or redirected the conflicting parts of `instruction-creator`, `information-creator`, `discovery-protocol`, `change-propagation`, `work-summary`, `repository`, `shared-instructions`, `changelog-creator`, `no-session-links`, `security-creator`, `versioning`, `branch-and-commit` (task 1 is now `plan/{slug}`), `anthropic-agent-skills`, and `mcp-builder`. `gate-enforcement` had no conflict and is unchanged.
- `commit-conventions`: agent-doc updates ride in the same commit, and a whole task is never batched into one commit.
- `scripts/validate.sh`: `OK: 45 skill(s) valid`. `claude plugin validate .`: passed, with the icon warning and the README install-line advice.

### Task 4 — docs/agents-memory

- Converted `.agents/memory/tasks/` into dated history entries under `.agents/history/2026/{MM}/`, and `.agents/memory/decisions/` into `.agents/decisions/0001`–`0004`; the three server decisions are superseded by `0005-skill-repository-conversion`.
- Converted `.agents/rules/` and `.agents/wiki/` into `.agents/plugin/` and `.agents/security/` domain docs and procedures under `.agents/skills/`; rules that only applied to the Rust server were dropped. Repository state became `project-status.md`; the unapplied plan-creator findings became a known issue.
- Deleted `.agents/index/`, `.agents/memory/`, `.agents/rules/`, and `.agents/wiki/`.
- Rewrote `AGENTS.md` as the memory entry file, `README.md` with the marketplace and clone install routes, and `wiki/` (overview, architecture, install, skills, security model). Deleted the server-only wiki pages: Docker, environment, setup, connector, and MCP-surface docs.
- `scripts/validate.sh`: `OK: 45 skill(s) valid`.

### Task 5 — release/6.0.7

- Set `version` to `6.0.7` in `.claude-plugin/plugin.json` and added `wiki/logs/6/0/7/CHANGELOG.md`.
- Filled the PR column, closed the open-work item, and updated `project-status.md`.
- No git tag.
