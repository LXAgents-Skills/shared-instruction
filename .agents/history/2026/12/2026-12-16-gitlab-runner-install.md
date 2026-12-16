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

## Tasks

### Task 1 — release/6.0.13

- `skills/gitlab-self-runner-install/SKILL.md`: section 2a (deb and rpm repository scripts read before running, version matching with the instance, pinned `gitlab-runner-helper-images`, `NO_DOCKER_PRUNE=1`, upgrades, the dotfile-free `gitlab-runner` home, signing key taken from GitLab's page because it rotates); two rows in the failure table. Description unchanged, so no text copies change.
- `version` 6.0.13, `wiki/logs/6/0/13/CHANGELOG.md`, [[project-status]].
