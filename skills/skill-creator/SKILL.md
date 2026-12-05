---
name: skill-creator
description: How to work with an external MCP server, skill, plugin, or marketplace without vendoring it, and how to create a skill when a skill repository is the thing being built. Use this skill whenever the user hands you an MCP server, a skill, a plugin, a marketplace, or a clone of one, asks how an external tool works, or asks you to create or change a skill.
---

# Skill Creator

Two jobs, kept apart because they point in opposite directions. **Using** an external
capability — an MCP server, a skill, a plugin, a marketplace — means following it while
you work and leaving no copy of it in any repository. **Creating** a skill means writing
one in a repository whose product is skills. The first is the common case, so it comes
first.

## A. Using an external capability

### The rule

**Use it where it lives. Never vendor it, and never write it down in a repository.**

| What you were handed or asked about | What you do |
|---|---|
| An MCP server that is connected to the session | Call its tools as the task needs them. Follow what they return. |
| A skill or plugin that is installed | Use it when its description says it applies. Follow it. |
| One that is not installed or connected | Tell the user what it is and how they could install it for themselves (their own client configuration, outside the repository). Do not install it into the repository. |
| A repository, zip, or pasted source of one | Read it to answer the question in front of you. Do not copy it into the repository. If the user wants the source on disk, give them the clone command to run outside the repository you are working in. |
| A clone of one already sitting inside a repository you are working in | Point it out to the user as a finding. Do not delete it unasked; do not build on it. |

**Do not write its content into a repository** — not its instructions, prompts, tool
lists, configuration, or a summary of them, in `AGENTS.md`, `.agents/**`, a wiki page, or
anywhere else. The `agents-memory` skill states this rule; it applies here in full,
including to a "record of how the tool works".

**Do not add registration files or settings** (an `.mcp.json`, a plugin or marketplace
entry in project settings) unless the user explicitly asks for that change in that
repository.

### Why

The content of an MCP server, plugin, or skill is operating instruction for the agent
using it, not repository content. Some of it is private and must not be published with a
repository. All of it can change, move, or disappear upstream at any time. A copy leaks
the private parts and drifts silently from the original, and the next agent then obeys
the stale copy instead of the live one. Using the tool in place always gets the current
version.

### When the tool is unavailable

If a capability the task needs is not in your tool list, **say so plainly** and continue
with what you have. Never rebuild its instructions from memory: a reconstruction looks
authoritative and is neither current nor reviewed.

### When the repository's own code integrates with an external service

That is different from a tool you use. If the repository's code calls a service, its
agent docs may describe the integration at the contract level — names, endpoints,
environment variable names, where the client code lives — as the `agents-memory` skill
directs. That describes the repository, not the external tool.

## B. Creating a skill

Create a skill only where skills are the product: a skill or plugin source repository
(for example one with `.claude-plugin/plugin.json` and a `skills/` folder), or a location
the user names. That is the one case where writing skill content into a repository is the
task itself. A repository's own procedures under `.agents/skills/` are agent docs, owned
by the `agents-memory` skill, and are never a copy of an external skill.

1. **One subject per skill.** A skill that wants two unrelated triggers is two skills.
2. **Name it** in lowercase kebab-case, at most 64 characters, and make the folder name
   match: `skills/{name}/SKILL.md`.
3. **Write the frontmatter.** `name` and `description`. The description says what the
   skill is **and when to use it** — the trigger condition, stated plainly enough that a
   client picks the skill up without being told to. It is the only text a client reads
   before deciding to load the skill, so it is routing information, not a summary. The
   `anthropic-agent-skills` skill gives the allowed keys and the length limits.
4. **Write the body** in this order:
   * **Lead with the answer.** The first paragraph settles the question the reader came
     with.
   * **The rules that actually bind**, with values where a limit exists.
   * **A table per shape** — fields, limits, layout, differences.
   * **A worked example** when the format is fiddly.
   * **The why**, once, where it changes what someone would do.
5. **Put long reference material beside it** (`references/`, `scripts/`) rather than in
   `SKILL.md`, and say in the body when to read each file.
6. **Validate** with whatever the repository provides (a validation script, the client's
   plugin validator) and fix every error.

**What not to write in a skill:**

* Facts about one repository. A skill is read in many repositories; a repository's own
  facts belong in that repository's agent docs.
* A copy of another skill, plugin, or MCP server. Name it and say when to use it instead.
* A placeholder. A skill with no real content looks like coverage and delivers nothing.

## What this skill refuses

* Cloning, installing, or vendoring an MCP server, a skill, a plugin, or a marketplace
  into a repository.
* Writing an external capability's content, or a record of it, into a repository.
* Writing an instruction file on its own initiative. If the finding is "a rule should say
  X", propose it to the user; do not write it.
