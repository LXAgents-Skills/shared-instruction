---
name: 2026-12-16 Release Commit Type
description: Task record for making the release commit `release: {version}` instead of `chore(release): …`, setting squash messages on GitHub and GitLab merges, correcting stale glab flags, and releasing 6.0.15.
tags:
  - agents/history
  - area/plugin
date: 2026-12-16
related:
  - "[[skill-publishing]]"
---

# 2026-12-16 Release Commit Type

## Summary

The owner asked why release commits are `chore(release): …` and asked for `release:` instead, in every skill that names the form, with one branch and one pull request, squash-merged. The form came from `commit-conventions`, `branching-strategy` and `plan-creator`. Checking `gitlab-merge-requests` against glab 1.x found flags that no longer exist.

## Plan

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Release commit type and release 6.0.15 (one branch, owner request) | `release/6.0.15` | |

## Tasks

### Task 1 — release/6.0.15

- `commit-conventions`: `release` is a commit type for the release commit alone, `release: {version}` with no scope; a squash merge adds the number; a repository whose commit linter checks types adds it.
- `branching-strategy`, `plan-creator`: the release branch's squashed commit is `release: {version}`.
- `github-pull-requests`: set the squash subject with `--subject` in the commit format, with examples.
- `gitlab-merge-requests`: the same with `--squash-message`; replaced flags glab 1.x does not have (`--squash-commit-message`, `--squash-commit-description`, `--merge`, `--when-pipeline-succeeds`, `glab mr create --merge-when-pipeline-succeeds`) with `--squash-message` and `--auto-merge`; `--remove-source-branch` deletes only the server branch. The name already fits; descriptions unchanged, so no text copies change.
- Patch version as the release skill says (no larger bump asked): `version` 6.0.15, `wiki/logs/6/0/15/CHANGELOG.md`, [[project-status]]. Earlier release notes keep `chore(release)`: released logs are not rewritten.
