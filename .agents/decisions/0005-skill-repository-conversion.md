---
name: 0005 Skill Repository Conversion
description: The repository ships its instruction set as a Claude Code skill plugin, one skill per former tool, instead of a Rust MCP server, and its agent docs follow the agents-memory layout.
tags:
  - agents/decision
date: 2026-12-04
status: accepted
related:
  - "[[2026-12-04-skill-repo-conversion]]"
  - "[[plugin-layout]]"
---

# 0005 Skill Repository Conversion

## Context

The repository served `content/` as one read-only MCP tool per file from a Rust server (`rmcp`, `axum`), with an `automation` hub that every session read first, a stdio and an HTTP transport, a bearer token, and a Docker image. The organization moved to Agent Skills distributed as Claude Code plugins, and `LXAgents-Skills/memory` (the `agents-memory` skill) became the authority for `AGENTS.md` and `.agents/**`.

## Decision

- Ship the set as the plugin `lxagents-shared-instruction`, which is also its own one-plugin marketplace: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, and one `skills/{name}/SKILL.md` per former tool.
- A skill's name is the old tool id without the `lxagents_skills_shared_instruction_` prefix, in kebab-case. Its `description` carries the trigger condition the hub used to give; the hub is gone.
- Remove the server, its tests, the Cargo files, and the Docker files. Nothing is built.
- Where a skill disagreed with the `agents-memory` skill, the skill changed: `index-creator`, `memory-creator`, and `memory-policy` were removed, and the rest were redirected.
- Convert `AGENTS.md` and `.agents/` to the agents-memory layout.
- Release it as `6.0.7`, a patch, on the owner's standing preference for patch releases.

## Consequences

- Supersedes [[0001-express-for-http-transport]], [[0003-http-bearer-token]], and [[0004-rust-rmcp-and-axum]].
- `scripts/validate.sh` and `claude plugin validate .` replace `cargo test`.
- Clients that registered the MCP server, and any deployment of the HTTP transport, stop working once `master` carries this change; see [[known-issues]].

## Evidence

- [[2026-12-04-skill-repo-conversion]]
