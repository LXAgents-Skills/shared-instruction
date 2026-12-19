# shared-instruction

The **LXAgents shared agent instruction set**, shipped as Agent Skills in the Claude Code
plugin `lxagents-shared-instruction`. It holds the conventions every LXAgents repository
follows — branching, commits, pull requests, planning and releases, the creators, the
directory layout, and the GitHub and GitLab references — so that repositories install them
instead of copying them.

Each skill is installed as `lxagents-shared-instruction:{skill-name}`. Its `description`
says when it applies, so Claude Code loads it on its own when a task needs it.

## Install

In Claude Code:

```text
/plugin install lxagents-shared-instruction --marketplace LXAgents-Skills/shared-instruction
```

Or from a clone:

```bash
git clone https://github.com/LXAgents-Skills/shared-instruction
claude --plugin-dir ./shared-instruction
```

Other agents that read Agent Skills folders can use `skills/` directly.

## What is in this repository

| Path | What it is |
|------|------------|
| `skills/{skill-name}/SKILL.md` | One skill per folder; the folder name is the skill name |
| `.claude-plugin/` | Plugin and marketplace manifests |
| `scripts/validate.sh` | Checks the manifests, the skills and the agent docs |
| `wiki/` | Human documentation; release notes in `wiki/logs/` |

## Develop

```bash
./scripts/validate.sh
claude plugin validate .
```

A change under `skills/` changes the behaviour of every repository that installs the
plugin, so it ships as a versioned release with a changelog in `wiki/logs/`.

## Documentation

- [Overview](wiki/information/overview.md): what the set is and why it is a plugin
- [Architecture](wiki/information/architecture.md): how the skills are laid out and named
- [Skills](wiki/reference/skills.md): every skill in the plugin
- [Install](wiki/guides/install.md): installing the plugin for yourself or a team
- [Security model](wiki/security/security-model.md): what the skills can and cannot do

## Working with agents

Agents start at [`AGENTS.md`](AGENTS.md); their docs live in `.agents/`.

## License

MIT. See [`LICENSE`](LICENSE).

## Always On

The plugin ships two hooks (`hooks/`): a SessionStart hook that prints `skills/auto/SKILL.md`, the index of every skill with its trigger and untrigger, so every session reads it without invoking a skill, and a UserPromptSubmit hook that repeats the plan, branch, commit, and discovery order before every message.
