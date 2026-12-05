---
name: 2026-12-05 Always-On Hook
description: Task record for adding a SessionStart hook so the lxagents-shared-instruction skills apply in every session, and releasing 6.0.8.
tags:
  - agents/history
  - area/plugin
date: 2026-12-05
related:
  - "[[open-work]]"
---

# 2026-12-05 Always-On Hook

## Summary

Adds `hooks/hooks.json` and `hooks/session-start.md`, the same mechanism `lxagents-memory` uses. On every session start, Claude Code runs the hook, which prints `session-start.md` into the context, so the shared-instruction skills apply without being invoked. Released as 6.0.8 on one branch and one pull request, at the owner's request.
