---
name: 2026-12-14 Repository Skills Never Copy Plugin Skills
description: Task record for making repository-skills forbid copying plugin skill content into .agents/skills/, with an overlap check before writing, and releasing 6.0.10.
tags:
  - agents/history
  - area/plugin
date: 2026-12-14
related:
  - "[[2026-12-14-skill-order-and-repo-skills]]"
---

# 2026-12-14 Repository Skills Never Copy Plugin Skills

## Summary

The owner asked whether `repository-skills` prevents plugin skill content from being written into a repository's `.agents/skills/`, and to enforce it if not. It only listed such content as belonging "nowhere". Done on one branch and one pull request, at the owner's request.

## Changes

- `repository-skills`: new section *Never a copy of a plugin skill (strict)*: no copying, paraphrasing, summarizing, excerpting, or adapting; an overlap check against installed skills before writing; no repository skill named like an installed one. Conversion reports a file that restates an installed skill as a finding instead of converting it. The description fires before anything is written to `.agents/skills/`.
- Release 6.0.10: `version` in `.claude-plugin/plugin.json`, `wiki/logs/6/0/10/CHANGELOG.md`, [[project-status]].
