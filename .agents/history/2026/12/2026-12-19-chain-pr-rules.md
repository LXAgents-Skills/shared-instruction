---
name: 2026-12-19 Chain PR and Release Branch Rules
description: Task record for deciding chain versus independent pull and merge requests, and for assembling a release branch from user-selected PRs/MRs, across the planning, branching and GitHub/GitLab skills.
tags:
  - agents/history
  - area/plugin
date: 2026-12-19
related:
  - "[[skill-publishing]]"
---

# 2026-12-19 Chain PR and Release Branch Rules

## Summary

The owner asked for chain PR/MR rules and release-branch rules in the existing skills, with no new skill. When the owner has not said, ask; when the owner is away, continuous work becomes a chain of stacked PRs/MRs and other work becomes independent ones. A release branch is assembled from user-selected PRs/MRs by squash merge, then opened as one Release PR/MR. The owner approved the plan and the merges. The version still needs an answer.

## Plan

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Task record | `plan/chain-pr-rules` | |
| 2 | Chain rules in planning and branching skills | `feat/chain-rules` | |
| 3 | PR/MR skills, PR template, shared forge page, Windows cmd notes | `feat/pr-mr-skills` | |
| 4 | Release | `release/{version}` | |

## Tasks

### Task 1 — plan/chain-pr-rules

- Wrote this record and the open-work item.

### Task 2 — feat/chain-rules

- `plan-creator`: section C decides chain or independent (follow the user, else ask, else decide by whether task `k` needs task `k-1`'s result, and say so); the stacking, pull request target, chain index and merge-order bullets apply to chains only; new *Releasing selected pull requests* procedure (parse per repository, verify, version per repository, `release/{version}` from the default branch, squash-merge the selected pull requests in dependency order, one `Release {version}` pull request, no merge without a yes).
- `branching-strategy`, `branch-and-commit`: same chain or independent split; the final check is a tree diff, not ancestry, because squash merges leave no ancestry.

### Task 3 — feat/pr-mr-skills

- `github-pull-requests`, `gitlab-merge-requests`: chain or independent by base/target branch, bottom-up merging with re-target checks, a release pull/merge request section (re-target selected requests onto `release/{version}`, squash without deleting sources, one `Release {version}` request), and Windows cmd.exe notes.
- `pull-request-template`: merge-order line for chains only; release pull request title and body.
- `git-hosting-common`: shared fact for chains, release branches, and per-repository isolation.
- `versioning`: each repository has its own version when a release spans several.
