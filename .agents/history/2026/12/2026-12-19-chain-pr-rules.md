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

The owner asked for chain PR/MR rules and release-branch rules in the existing skills, with no new skill. When the owner has not said, ask; when the owner is away, continuous work becomes a chain of stacked PRs/MRs and other work becomes independent ones. A release branch is assembled from user-selected PRs/MRs by squash merge, then opened as one Release PR/MR. The owner approved the plan and the merges. The owner later said a release branch is made only when asked, so this work ships no version.

## Plan

The owner dropped the `plan/{slug}` record branch mid-run (see Task 3), so the record rides in task 1's first commit. Tasks 1 and 2 below were first pushed as 2 to 4 of a list that began with `plan/chain-pr-rules`; that branch holds only the record commit, which `feat/chain-rules` already contains, and is not opened as a pull request.

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Chain rules in planning and branching skills, with this record | `feat/chain-rules` | |
| 2 | PR/MR skills, PR template, shared forge page, Windows cmd notes | `feat/pr-mr-skills` | |
| 3 | Drop the plan branch from the rules | `feat/drop-plan-branch` | |
| 4 | Move the working plan to the home folder | `feat/global-plan` | |
| 5 | Release only when asked | `feat/release-on-request` carries the rule; no release branch is made | |

## Tasks

### Task 1 (record commit) — plan/chain-pr-rules, carried by feat/chain-rules

- Wrote this record and the open-work item.

### Task 1 — feat/chain-rules

- `plan-creator`: section C decides chain or independent (follow the user, else ask, else decide by whether task `k` needs task `k-1`'s result, and say so); the stacking, pull request target, chain index and merge-order bullets apply to chains only; new *Releasing selected pull requests* procedure (parse per repository, verify, version per repository, `release/{version}` from the default branch, squash-merge the selected pull requests in dependency order, one `Release {version}` pull request, no merge without a yes).
- `branching-strategy`, `branch-and-commit`: same chain or independent split; the final check is a tree diff, not ancestry, because squash merges leave no ancestry.

### Task 2 — feat/pr-mr-skills

- `github-pull-requests`, `gitlab-merge-requests`: chain or independent by base/target branch, bottom-up merging with re-target checks, a release pull/merge request section (re-target selected requests onto `release/{version}`, squash without deleting sources, one `Release {version}` request), and Windows cmd.exe notes.
- `pull-request-template`: merge-order line for chains only; release pull request title and body.
- `git-hosting-common`: shared fact for chains, release branches, and per-repository isolation.
- `versioning`: each repository has its own version when a release spans several.

### Task 3 — feat/drop-plan-branch

- The owner chose to drop the `plan/{slug}` branch everywhere. `plan-creator`: the release is the only reserved slot, task 1's first commit creates the record, and the chain index sits in task 1's pull request. `branching-strategy`: `plan` is no longer a branch type. `branch-and-commit`, `shared-instructions`: same.

### Task 4 — feat/global-plan

- The owner kept the plan but not its branch, and moved the working plan to `{HOME}/.agents/plans/{plan-id}/` (`%HOME%` on Windows): `tasks.md` is the center with checkboxes, each other file one subject. `plan-id` is `{YYYY-MM-DD}-{slug}`; plans from different organizations, repositories and providers sit side by side, and one plan may cover several repositories through a repositories table in `tasks.md`.
- `plan-creator`: rewrote the folder rules, dropped the `git check-ignore` precondition (nothing to ignore outside a repository), changed existence check, gate, deletion, and refusals. `directories`, `repository`, `shared-instructions`: new path. The task record still lives in the repository history entry, written in task 1's first commit.

### Task 5 — feat/release-on-request

- The owner ruled that a release branch is created only when asked, from the PRs the owner names. `plan-creator`: no release task; the last work task closes the record and fills the `PR` column; the release procedure begins only on request and `release/{version}` is never listed in a plan. `branching-strategy`, `branch-and-commit`, `shared-instructions`: same. `AGENTS.md`, [[skill-publishing]], `cut-a-release`: a release needs the owner's request; this change set bumps no version and adds no changelog.
- Closing: this is the last work task, so the open-work item is removed and [[project-status]] updated here.
