# Install

## From the marketplace

In Claude Code:

```text
/plugin install lxagents-shared-instruction --marketplace LXAgents-Skills/shared-instruction
```

## From a clone

```bash
git clone https://github.com/LXAgents-Skills/shared-instruction
claude --plugin-dir ./shared-instruction
```

Pull the clone to update it.

## Check that it loaded

Run `/plugin` in Claude Code and look for `lxagents-shared-instruction`. Its skills appear
as `lxagents-shared-instruction:{skill-name}`; see [Skills](../reference/skills.md).

## Using it in a repository

Nothing is copied into the repository. Install the plugin where the agent runs; each skill
loads when its description matches the task. Do not vendor skill text into a repository:
a copy drifts from the published set.
