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
| 1 | Task record | `plan/skill-order-and-repo-skills` | |
| 2 | Fix the skill trigger order | `fix/skill-trigger-order` | |
| 3 | Add the repository-skills skill | `feat/repository-skills` | |
| 4 | Convert this repository's `.agents/skills/` | `refactor/agents-skills` | |
| 5 | Release | `release/6.0.9` | |

### Task 1 — plan/skill-order-and-repo-skills

Record written; open-work item added.
