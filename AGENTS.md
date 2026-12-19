---
name: Agent Entry File
description: Entry point for AI agents working in LXAgents-Skills/shared-instruction. Summarizes the repository and links to detailed docs, skills, current state, and history.
tags:
  - agents/entry
updated: 2026-12-05
---

# Agent Entry File

> [!info] Audience
> This file and everything under `.agents/` are written for AI agents working in this repository. Human-facing documentation lives in `README.md` and `wiki/`.

This repository is `LXAgents-Skills/shared-instruction`. Its product is the organization's shared agent conventions, shipped as Agent Skills under `skills/` in the Claude Code plugin `lxagents-shared-instruction`, which is also its own one-plugin marketplace. Each skill is installed as `lxagents-shared-instruction:{skill-name}`. There is no server and no build step.

A change under `skills/` changes the behaviour of every repository that installs the plugin, so it reaches consumers only in a release. Every plan ends with a release task, and the owner names the PRs that are merged.

## Tech Stack

- Markdown skills (`SKILL.md` with YAML frontmatter) and Claude Code plugin manifests in JSON.
- Bash for `scripts/`; `scripts/validate.sh` uses `python3` or `node` for its JSON check.

## Repository Map

| Path | Purpose |
|------|---------|
| `skills/{skill-name}/SKILL.md` | The product: one Agent Skill per folder, each standing alone |
| `skills/auto/SKILL.md` | Index of every skill: title, id, description, trigger, untrigger; printed at session start |
| `hooks/` | SessionStart hook printing `skills/auto/SKILL.md`; UserPromptSubmit hook |
| `.claude-plugin/` | `plugin.json` and `marketplace.json` |
| `scripts/validate.sh` | Validates manifests, skills, `skills/auto`, and agent docs |
| `README.md`, `wiki/` | Human documentation; release notes in `wiki/logs/{Major}/{Minor}/{Patch}/` |
| `.claude/CLAUDE.md` | Imports this file for Claude Code |

## Documentation

- [Plugin Layout](.agents/plugin/plugin-layout.md): manifests, skill naming, and validation
- [Skill Publishing](.agents/plugin/skill-publishing.md): why every skill change is a release, and what belongs in `skills/`
- [Skill Text Copies](.agents/plugin/skill-text-copies.md): places outside `skills/` that repeat skill names or descriptions
- [Skill Content Security](.agents/security/skill-content-security.md): the published skills are the attack surface

## Working Rules

- Before starting a task, read Project Status and Open Work.
- After changing the repository, update the affected `.agents/` files and add a history entry, as described in [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md).
- Never write the content of MCP servers, plugins, or external skills into this repository. This repository's own `skills/` are the only exception, because they are the product.
- Never change `version` in `.claude-plugin/plugin.json` without the owner's approval.
- Never write a link or identifier for an assistant or tool session into a file, commit, branch, tag, or pull request.

## Skills

- [Change a Skill](.agents/skills/change-a-skill/SKILL.md): add, rename, change, or remove a skill in `skills/`
- [Validate the Plugin](.agents/skills/validate-plugin/SKILL.md): check manifests, skills, and agent docs before committing
- [Cut a Release](.agents/skills/cut-a-release/SKILL.md): ship a new plugin version as the last task of a plan, from the PRs the owner names, then tag `v{version}`
- [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md): how this repository's agent docs are organized and kept current

## State and History

- [Project Status](.agents/state/project-status.md): current state of the repository
- [Open Work](.agents/state/open-work.md): in-progress and planned work
- [Known Issues](.agents/state/known-issues.md): known bugs and limitations
- [History Index](.agents/history/history-index.md): chronological record of changes
- [Decisions Index](.agents/decisions/decisions-index.md): significant technical decisions
