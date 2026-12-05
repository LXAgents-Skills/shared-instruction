# Architecture

The repository is a Claude Code plugin that is also its own one-plugin marketplace.

| Path | Role |
|------|------|
| `.claude-plugin/plugin.json` | Plugin name `lxagents-shared-instruction`, version, description, author, license |
| `.claude-plugin/marketplace.json` | Marketplace `lxagents-shared-instruction` with one plugin entry whose source is `./` |
| `skills/{skill-name}/SKILL.md` | One Agent Skill per folder |
| `scripts/validate.sh` | Checks the manifests, every skill, and the agent docs |

## Skills

- The folder name is the skill's `name`: lowercase kebab-case, at most 64 characters.
- Frontmatter holds only `name` and `description`. The description is one line, at most
  1024 characters, and says what the skill is and when to use it.
- Each skill stands alone. When it needs another skill's fact it states the fact; it names
  another skill only as "the `{skill-name}` skill".
- Installed, a skill is addressed as `lxagents-shared-instruction:{skill-name}`.

## Validation

`./scripts/validate.sh` parses both manifests, checks every `SKILL.md` for frontmatter, a
`name` equal to its folder, and a description within the limits, and checks the agent docs
under `.agents/`. `claude plugin validate .` checks the plugin as Claude Code loads it.

## Releases

A release bumps `version` in `.claude-plugin/plugin.json` and adds
`wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md`. The version changes only with the owner's
approval.
