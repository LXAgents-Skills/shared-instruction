---
name: 2026-12-16 GitLab Self-Runner Install Skill
description: Task record for adding the gitlab-self-runner-install skill, which sets up a self-managed GitLab runner with the docker executor, and releasing 6.0.12.
tags:
  - agents/history
  - area/plugin
date: 2026-12-16
related:
  - "[[skill-publishing]]"
---

# 2026-12-16 GitLab Self-Runner Install Skill

## Summary

The owner set up a self-managed GitLab runner in a Codespace after a group ran out of shared-runner compute minutes, and hit four failures in turn: jobs still sent to shared runners (`ci_quota_exceeded`), the `shell` executor ignoring `image:` (`rustup: command not found`), `missing docker configuration`, and a runner token pasted into a chat. The owner asked for a skill so the next setup does not start from scratch.

## Plan

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Task record | `plan/gitlab-self-runner` | #45 |
| 2 | Skill `gitlab-self-runner-install` | `feat/gitlab-self-runner-install` | #48 (replaced #46) |
| 3 | Release 6.0.12 | `release/6.0.12` | #47 |

## Tasks

### Task 1 — plan/gitlab-self-runner

- This record, the history index entry, and the open-work item.

### Task 2 — feat/gitlab-self-runner-install

- `skills/gitlab-self-runner-install/SKILL.md`: read the failure reason first, machine and Codespace limits, runner creation and `glrt-` token handling (never through a chat; reset if exposed), `config.toml` with `[runners.docker]`, turning off shared runners, the runner settings check, a failure table in the order failures appear, and why docker rather than shell.
- `wiki/reference/skills.md` lists it; [[plugin-layout]] counts 47 skills.

### Task 3 — release/6.0.12

- `version` 6.0.12 in `.claude-plugin/plugin.json`, `wiki/logs/6/0/12/CHANGELOG.md`, [[project-status]] at 47 skills, open-work item removed, PR column filled.
