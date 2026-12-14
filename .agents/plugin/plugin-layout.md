---
name: Plugin Layout
description: How this repository is laid out as a Claude Code plugin and marketplace, how skills are named, and how the layout is validated.
tags:
  - agents/domain
  - area/plugin
related:
  - "[[skill-publishing]]"
  - "[Change a Skill](../skills/change-a-skill/SKILL.md)"
source-paths:
  - .claude-plugin/
  - skills/
  - scripts/validate.sh
updated: 2026-12-04
---

# Plugin Layout

The repository is the Claude Code plugin `lxagents-shared-instruction` and its own one-plugin marketplace. Nothing is built or served; the plugin is a folder of Agent Skills.

## Structure

| Path | Role |
|------|------|
| `.claude-plugin/plugin.json` | Plugin manifest: `name` `lxagents-shared-instruction`, `version`, `description`, `author`, `repository`, `license`, `keywords`. The `version` is the release version. |
| `.claude-plugin/marketplace.json` | Marketplace manifest named `lxagents-shared-instruction`, one plugin entry with `source` `./`. |
| `skills/{name}/SKILL.md` | One skill per folder. 46 skills. |
| `scripts/validate.sh` | Checks the manifests are valid JSON, every `skills/*/SKILL.md` frontmatter, and the agent docs' frontmatter and unique file names. Prints `OK: {n} skill(s) valid` or one `FAIL:` line per problem. |
| `.claude/CLAUDE.md` | Imports `AGENTS.md` for Claude Code. Holds no content of its own. |

## Rules and Invariants

- The skill folder name equals the frontmatter `name`: lowercase kebab-case, at most 64 characters.
- Frontmatter is `name` and `description` only. The `description` is one line, at most 1024 characters, with no angle brackets, and states what the skill is and when to use it. It is the skill's only trigger: there is no hub.
- Skill names came from the former MCP tool ids without the `lxagents_skills_shared_instruction_` prefix. The GitHub and GitLab skills keep their forge prefix (`github-api`, `gitlab-ci`) because four base names exist on both forges.
- Installed, the skills are namespaced `lxagents-shared-instruction:{name}`.
- A skill may name another skill of this plugin, or the `agents-memory` skill of the `lxagents-memory` plugin, but never copies another skill's procedure.

## Validation

```bash
./scripts/validate.sh
claude plugin validate .
```

`claude plugin validate .` warns that the plugin has no icon; that warning is known and accepted ([[known-issues]]).

## Always-On Hook

`hooks/hooks.json` registers a SessionStart command that prints `hooks/session-start.md`, the same mechanism `lxagents-memory` uses, and a UserPromptSubmit command that prints `hooks/every-prompt.md` before every user message. The per-prompt text names only the always-run order (`plan-creator`, `branching-strategy`, `commit-conventions`, `discovery-protocol`); keep it one line and in step with those skill names. Both are reminders the model reads, not a mechanism that loads a skill. The session-start text tells every session to apply the skills without being invoked. Keep it short and keep it in step with the skill names.
