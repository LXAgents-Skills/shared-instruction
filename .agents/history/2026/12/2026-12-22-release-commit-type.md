---
name: Release Commit Type Kept
description: Change record restoring the release commit as release: {version} while the pull request title stays Release {version}.
tags:
  - agents/history
updated: 2026-12-22
---

# Release Commit Type Kept

## Summary

The owner clarified that the commit is `release: {version}` and only the pull or merge request title is `Release {version}`. [[2026-12-22-release-commit-subject]] had changed the commit as well; this change restores it.

## Plan

| # | Title | Branch | PR |
|---|-------|--------|----|
| 1 | Restore the release commit type | `fix/release-commit-type` | |
| 2 | Release 6.0.19 | `release/6.0.19` | |

## Changes

### Task 1 — fix/release-commit-type

- `commit-conventions`: `release` is a commit type again, `release: {version}`, and the text says the request title is `Release {version}` so the squash subject is set by hand.
- `branching-strategy`, `plan-creator`, `github-pull-requests`, `gitlab-merge-requests`: the squash subject and the release commit read `release: {version}` again.

### Task 2 — release/6.0.19

- Version `6.0.19` (patch, wording only) with `wiki/logs/6/0/19/CHANGELOG.md`. The task 1 pull request was squash-merged into this branch, and the owner told the agent to merge the release pull request into master. The release is squashed as `release: 6.0.19`, and the tag `v6.0.19` follows.
- Closing: last task, so the open-work item is removed and [[project-status]] updated here.
