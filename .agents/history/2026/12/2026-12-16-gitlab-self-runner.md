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
| 1 | Task record | `plan/gitlab-self-runner` | |
| 2 | Skill `gitlab-self-runner-install` | `feat/gitlab-self-runner-install` | |
| 3 | Release 6.0.12 | `release/6.0.12` | |

## Tasks

### Task 1 — plan/gitlab-self-runner

- This record, the history index entry, and the open-work item.
