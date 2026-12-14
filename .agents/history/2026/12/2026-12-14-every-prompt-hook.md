---
name: 2026-12-14 Every-Prompt Hook
description: Task record for adding a UserPromptSubmit hook that repeats the plan, branch, commit, and discovery order before every user message, and releasing 6.0.11.
tags:
  - agents/history
  - area/plugin
date: 2026-12-14
related:
  - "[[2026-12-14-skill-order-and-repo-skills]]"
---

# 2026-12-14 Every-Prompt Hook

## Summary

The owner asked whether `discovery-protocol` runs without being named. It did not reliably: a skill description only fires when the model matches it, and the SessionStart text is read once per session. Proposed under `discovery-protocol` and approved by the owner: a UserPromptSubmit hook that puts the always-run order in front of every user message. Done on one branch and one pull request.

## Changes

- `hooks/hooks.json`: UserPromptSubmit entry printing `hooks/every-prompt.md` (new, one line).
- [[plugin-layout]] and `README.md` describe both hooks; they are reminders, not a mechanism that loads a skill.
- Release 6.0.11: `version` in `.claude-plugin/plugin.json`, `wiki/logs/6/0/11/CHANGELOG.md`, [[project-status]].

## Verification

- The hook command, run with `CLAUDE_PLUGIN_ROOT` set to the repository, prints the reminder.
