---
name: Release Commit Subject
description: Change record for the release commit subject changing from release: {version} to Release {version}.
tags:
  - agents/history
updated: 2026-12-22
---

# Release Commit Subject

## Summary

The owner asked that the release commit show as `Release {version}` instead of `release: {version}`. The owner approved the plan and the squash merges while away, with one branch for the change and one for the release.

## Plan

| # | Title | Branch | PR |
|---|-------|--------|----|
| 1 | Change the release commit subject | `fix/release-commit-subject` | |
| 2 | Release 6.0.18 | `release/6.0.18` | |

## Changes

### Task 1 — fix/release-commit-subject

- `commit-conventions`: `release` is no longer a commit type. The release commit is the one exception to the format: `Release {version}`, with `(#n)` added by a squash merge.
- `branching-strategy`, `plan-creator`, `github-pull-requests`, `gitlab-merge-requests`: the squash subject and the release commit read `Release {version}`. The branch stays `release/{version}` and the tag `v{version}`. No skill description changed, so `auto` is unchanged.
