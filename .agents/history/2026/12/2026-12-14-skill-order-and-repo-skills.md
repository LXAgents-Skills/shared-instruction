---
name: 2026-12-14 Skill Order and Repository Skills
description: Task record for making plan-creator, branching-strategy, and commit-conventions run in a fixed order on every task, adding the repository-skills skill, and releasing 6.0.9.
tags:
  - agents/history
  - area/plugin
date: 2026-12-14
related:
  - "[[open-work]]"
---

# 2026-12-14 Skill Order and Repository Skills

## Summary

The owner reported that agents sometimes work without the plan-creator, commit-conventions, and branching-strategy skills, and asked that all three always run: plan when the user gives a task, branching-strategy inside planning to name the branches, and commit-conventions after planning and before the work starts. Causes found: plan-creator and branch-and-commit restated the branch and commit formats inline without naming the two skills, and the triggers fired late (`branching-strategy` only for a new branch, `commit-conventions` only at commit time, plan-creator only for multi-step requests with a one-step exemption).

The owner also asked that each repository's `.agents/skills/` become real skill folders, specific to that repository and used only when named, defined in this repository. The same change runs in LXAgents-Skills/memory (agents-memory) and in agentic, security, template, and local.

## Tasks

| # | Task | Branch | PR |
|---|------|--------|----|
| 1 | Task record | `plan/skill-order-and-repo-skills` | #37 |
| 2 | Fix the skill trigger order | `fix/skill-trigger-order` | #38 |
| 3 | Add the repository-skills skill | `feat/repository-skills` | #39 |
| 4 | Convert this repository's `.agents/skills/` | `refactor/agents-skills` | #40 |
| 5 | Keep discovery-protocol active on every task | `feat/discovery-protocol` | #42 |
| 6 | Release | `release/6.0.9` | #41 |

### Task 1 — plan/skill-order-and-repo-skills

Record written; open-work item added.

### Task 2 — fix/skill-trigger-order

- `plan-creator`: new section *The three skills, in a fixed order*; the trigger is now every task that changes anything (the one-step exemption covers read-only requests only); §C reads `branching-strategy` while writing the task list instead of restating branch and commit formats; §D reads `commit-conventions` before the first change.
- `branching-strategy`: description fires while planning; `plan` added as an allowed type for task 1 (it was used by `plan-creator` but missing here).
- `commit-conventions`: description fires once the plan is approved, before the first change.
- `shared-instructions` §C and `branch-and-commit`: name the fixed order; `branch-and-commit` no longer restates the formats.
- `hooks/session-start.md` and `wiki/information/overview.md` updated to match.

### Task 3 — feat/repository-skills

- New skill `repository-skills`: a repository's own procedures live at `.agents/skills/{skill-name}/SKILL.md` (flat, one procedure per folder, SRP), in published-skill shape, only for procedures that cannot run in another repository, read only when the user, `AGENTS.md`, or another agent doc names them, and never registered with a client. Includes the conversion steps from `.agents/skills/{group}/{file}.md`.
- Copies updated per [[skill-text-copies]]: `wiki/reference/skills.md`; skill count 46 in [[plugin-layout]] and [[project-status]].

### Task 4 — refactor/agents-skills

- Moved `.agents/skills/{group}/{name}.md` to `.agents/skills/{name}/SKILL.md` for `change-a-skill`, `cut-a-release`, `maintain-agent-docs`, and `validate-plugin`; each is one procedure that only works in this repository. Frontmatter is `name`, `description`, `metadata` (tags, updated).
- Wikilinks to them became relative links in `AGENTS.md` and `.agents/**`.
- `scripts/validate.sh` exempts `SKILL.md` from the unique-file-name check.

### Task 5 — feat/discovery-protocol

Added at the owner's request during the work, with the owner's approval of the proposed text.

- `discovery-protocol`: fires on every task from the first message; findings can target a repository skill (`repository-skills`) as well as a shared skill or agent docs; the user is asked before anything a finding proposes is written.
- `shared-instructions` §C and `hooks/session-start.md`: `discovery-protocol` joins the always-run skills.

### Task 6 — release/6.0.9

- `version` 6.0.9 in `.claude-plugin/plugin.json`; `wiki/logs/6/0/9/CHANGELOG.md`.
- Open-work item removed; [[project-status]] updated.
