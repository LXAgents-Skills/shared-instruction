---
name: Always Release and Tag
description: Change record for the release task every plan ends with, and the v-prefixed tag rules.
tags:
  - agents/history
updated: 2026-12-19
---

# Always Release and Tag

## Summary

The owner reversed the earlier ruling that a release is made only when asked. Every plan now ends with a release task on `release/{version}`, even for one pull request, and the release is tagged `v{version}`. The owner approves the version by approving the plan.

## Plan

| # | Title | Branch | PR |
|---|-------|--------|----|
| 1 | Make the release task always present | `feat/release-always` | |
| 2 | Add tag rules and example commands | `feat/release-tags` | |
| 3 | Release the change set | `release/6.0.16` | |

## Changes

### Task 1 — feat/release-always

- `plan-creator`: the last slot is always the release task on `release/{version}`, the plan names the proposed version, new *Releasing* and *Tagging* sections (CI check first, then manual `git tag` with bash and Windows cmd examples).
- `branching-strategy`, `branch-and-commit`, `shared-instructions`: the release task is always present; the tag carries a `v`, the branch does not.
- `versioning`, `changelog-creator`: the plan carries the version proposal; tag format `v{version}`.
- `AGENTS.md`, [[skill-publishing]], `cut-a-release`: a release ends every plan. `skills/auto/SKILL.md` follows the new `plan-creator` description.

### Task 2 — feat/release-tags

- `git-hosting-common`, `github-pull-requests`, `gitlab-merge-requests`, `github-releases`: tag `v{version}` after the release request merges; check CI for an existing tag first, else make it with `git tag -a`, `git push origin`, and `git ls-remote --tags`; Windows `findstr` variants; never move or reuse a tag.

### Task 3 — release/6.0.16

- Version `6.0.16` (patch, as the rules change instructions without removing or renaming a skill) with `wiki/logs/6/0/16/CHANGELOG.md`. The owner's request to merge all branches counted as the release set: the two PRs above were squash-merged into this branch, which also carries the tag `v6.0.16` once the release PR merges.
- Closing: last task, so the open-work item is removed and [[project-status]] updated here.
