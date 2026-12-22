---
name: Project Status
description: Current state of the repository, including implemented capabilities, build and test health, and maturity, as last verified.
tags:
  - agents/state
updated: 2026-12-19
---

# Project Status

> [!abstract] Snapshot
> The shared instruction set ships as 47 Agent Skills plus the `auto` index in the Claude Code plugin `lxagents-shared-instruction`, released as `6.0.19`. The Rust MCP server is gone.

## Implemented Capabilities

- 47 skills and the `auto` index under `skills/`: complete, see [[skill-publishing]]
- Plugin and marketplace manifests: complete, see [[plugin-layout]]
- Validation script: complete, see [Validate the Plugin](../skills/validate-plugin/SKILL.md)

## Build and Test Health

| Check | Command | Last Result | Verified |
|-------|---------|-------------|----------|
| Repository validator | `./scripts/validate.sh` | pass | 2026-12-05 |
| Plugin validator | `claude plugin validate .` | pass, one warning (see [[known-issues]]) | 2026-12-05 |

## Versions and Environment

- Plugin version `6.0.19`, pinned in `.claude-plugin/plugin.json`. Nothing is built.

## Last Change

- [[2026-12-22-release-commit-type|2026-12-22 Release Commit Type Kept]]: released as 6.0.19
- [[2026-12-22-release-commit-subject|2026-12-22 Release Commit Subject]]: released as 6.0.18
- [[2026-12-20-pr-empty-sections|2026-12-20 Omit Empty Pull Request Sections]]: released as 6.0.17
- [[2026-12-19-release-always|2026-12-19 Always Release and Tag]]: released as 6.0.16; every plan ends with a release task and a `v{version}` tag
- [[2026-12-19-chain-pr-rules|2026-12-19 Chain PR and Release Branch Rules]]: released as 6.0.16
