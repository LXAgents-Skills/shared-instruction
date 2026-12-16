---
name: 2026-12-16 GitLab Runner Install Steps
description: Task record for adding the GitLab Runner package installation steps and two install failures to the gitlab-self-runner-install skill, and releasing 6.0.13.
tags:
  - agents/history
  - area/plugin
date: 2026-12-16
related:
  - "[[2026-12-16-gitlab-self-runner]]"
  - "[[skill-publishing]]"
---

# 2026-12-16 GitLab Runner Install Steps

## Summary

The owner gave GitLab's "Install GitLab Runner using the official GitLab repositories" page and asked whether `gitlab-self-runner-install` needs it. It did: the skill said only "installed from GitLab's packages". The owner asked for one pull request, squash-merged, with the version raised.

## Plan

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Install steps and release 6.0.13 (one PR, owner request) | `release/6.0.13` | #49 |
| 2 | Register without `--token`, release 6.0.14 (one branch, owner request) | `release/6.0.14` | #50 |

## Tasks

### Task 1 — release/6.0.13

- `skills/gitlab-self-runner-install/SKILL.md`: section 2a (deb and rpm repository scripts read before running, version matching with the instance, pinned `gitlab-runner-helper-images`, `NO_DOCKER_PRUNE=1`, upgrades, the dotfile-free `gitlab-runner` home, signing key taken from GitLab's page because it rotates); two rows in the failure table. Description unchanged, so no text copies change.
- `version` 6.0.13, `wiki/logs/6/0/13/CHANGELOG.md`, [[project-status]].

### Task 2 — release/6.0.14

- The owner updated the source page to GitLab's "Register runner" screen. Added to section 3: register without `--token` (shell history, process list), the token is shown only briefly and then lives only in `config.toml`, a saved copy of the page is an exposed token, `gitlab-runner run` to verify. The owner's copy held a live token: owner told to reset it; it was not copied anywhere.
- `version` 6.0.14, `wiki/logs/6/0/14/CHANGELOG.md`, [[project-status]].

