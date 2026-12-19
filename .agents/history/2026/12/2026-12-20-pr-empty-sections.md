---
name: Omit Empty Pull Request Sections
description: Change record for leaving out empty Added, Modified and Deleted sections in pull request bodies.
tags:
  - agents/history
updated: 2026-12-20
---

# Omit Empty Pull Request Sections

## Summary

The owner saw pull requests with a `Deleted` heading that said "None". `pull-request-template` already said to drop an empty section, but its "use exactly these sections" line and its description listed all five as required.

## Plan

| # | Title | Branch | PR |
|---|-------|--------|----|
| 1 | Omit empty Added, Modified and Deleted sections | `fix/pr-empty-sections` | |
| 2 | Release 6.0.17 | `release/6.0.17` | |

## Changes

### Task 1 — fix/pr-empty-sections

- `pull-request-template`: Overview and Summary are always written; Added, Modified and Deleted are omitted, heading included, when they have nothing. The description changes to match, and `auto` carries it verbatim.
- `branch-and-commit`: the body line says the same.
