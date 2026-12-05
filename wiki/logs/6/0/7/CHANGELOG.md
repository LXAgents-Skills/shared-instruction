# 6.0.7

**Released:** 2026-12-05

**The set is a skill plugin.** The Rust MCP server is gone. The instruction set ships as 45
Agent Skills in the Claude Code plugin `lxagents-shared-instruction`, which is its own
marketplace. Each former tool is a skill named after its tool id without the
`lxagents_skills_shared_instruction_` prefix, in kebab-case (`lxagents_skills_shared_instruction_github_api`
is now `github-api`). The `automation` hub is gone: each skill's description carries the
condition that used to activate it.

**The skills agree with the agents-memory skill.** The skills that prescribed
`.agents/index/`, `.agents/memory/`, `.agents/rules/` or `.agents/wiki/` no longer do; the
`agents-memory` skill of `LXAgents-Skills/memory` owns `AGENTS.md` and `.agents/**`.

**Consumers must:** remove the `lxagents-shared-instruction` MCP server registration and
install the plugin instead —
`/plugin install lxagents-shared-instruction --marketplace LXAgents-Skills/shared-instruction`,
or clone the repository and run `claude --plugin-dir <clone>`. Remove any "Shared instruction
tools" table and any instruction to call `lxagents_skills_shared_instruction_*` tools from
your `AGENTS.md`. Install the `lxagents-memory` plugin for the agent-doc layout.

This is a patch, by the owner's standing preference, even though the install route changes.

## Added

- **`skills/{name}/SKILL.md`**: one skill per former `content/` file, 45 in all.
- **`.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`**.
- **`scripts/validate.sh`**: checks the manifests, every skill, and the agent docs.

## Changed

- **`plan-creator`**: the task record is a history entry plus an open-work item; decisions go to
  `.agents/decisions/`; the stack merges in order with squash merges, verified by a tree diff.
- **`commit-conventions`**: never batch a whole task into one commit.
- **`directories`**: defers `AGENTS.md` and `.agents/**` to the agents-memory skill.
- **`skill-creator` and `mcp-server`**: use external tools in place; never record their content in
  a repository.
- **Every other skill** that named the old agent-doc layout now names the memory layout.
- **`AGENTS.md`, `.agents/`, `README.md` and `wiki/`**: rewritten for a skill repository.

## Removed

- **The server**: `src/`, `tests/`, `Cargo.toml`, `Cargo.lock`, `Dockerfile`, `.dockerignore`.
- **`content/automation.md`** and every MCP tool id.
- **Skills `index-creator`, `memory-creator`, `memory-policy`**: the agents-memory skill owns
  their subjects.
