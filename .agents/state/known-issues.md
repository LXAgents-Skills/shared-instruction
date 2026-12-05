---
name: Known Issues
description: Known bugs, limitations, and technical debt currently present in the repository.
tags:
  - agents/state
updated: 2026-12-05
---

# Known Issues

## No Plugin Icon ^no-plugin-icon

- **Where:** `.claude-plugin/`
- **Symptom:** `claude plugin validate .` reports the warning `ICON_MISSING`.
- **Workaround:** none needed; the plugin loads.
- **Evidence:** output of `claude plugin validate .` on 2026-12-05

## Unapplied Findings From the Plan Creator Merge ^plan-creator-findings

- **Where:** `skills/plan-creator/SKILL.md` and the creator skills
- **Symptom:** three findings raised in the `3.0.0` merge were never applied: a stale per-file version claim, the merging-gate sentence repeated across seven creators, and the gates never stated as one list.
- **Workaround:** none; each needs the owner's choice under the discovery protocol.
- **Evidence:** [[2026-09-29-merge-workflow]]
