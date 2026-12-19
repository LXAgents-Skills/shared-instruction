---
name: Add the auto Skill and Make Skills Independent
description: Change record for the auto index skill printed at session start and for skills that no longer name other skills.
tags:
  - agents/history
updated: 2026-12-19
---

# Add the auto Skill and Make Skills Independent

## Summary

The owner asked for an `auto` skill in every skill repository that lists every skill with title, id, description, trigger, and untrigger; for the session hook to print it; and for every skill to stand alone.

## Plan

| # | Title | Branch | PR |
|---|-------|--------|----|
| 1 | Add `auto`, print it at session start, make skills independent | `feat/auto-skill` | |

## Changes

- Added `skills/auto/SKILL.md`; `hooks/hooks.json` now prints it.
- No skill other than `auto` names another skill; `scripts/validate.sh` checks that `auto` matches each skill and that no other skill names one.
- 23 skills lose their references to other skills and to `agents-memory`: each states the fact it needs. `plan-creator` and `shared-instructions` state the plan, branch-name, and commit-format order as steps; the order also stands in `auto`'s standing rules.
- `hooks/session-start.md` is gone; the every-prompt hook is unchanged.
- Updated `AGENTS.md`, [[plugin-layout]], [[skill-publishing]], [[skill-text-copies]], [[project-status]], `README.md`, and `wiki/reference/skills.md`. No version change.
- No version change.
