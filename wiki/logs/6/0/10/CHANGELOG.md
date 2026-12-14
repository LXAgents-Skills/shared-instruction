# 6.0.10

**Released 2026-12-14.** `repository-skills` now forbids copying plugin skill content into a
repository's `.agents/skills/`.

## Changed

- `repository-skills`: never copy, paraphrase, summarize, excerpt, or adapt an installed or
  published skill, plugin, or MCP server into `.agents/skills/`. Before writing a repository
  skill, check the installed skills for overlap and name them instead; write only the part
  specific to the repository. A repository skill never takes an installed skill's name. A file
  that restates an installed skill is reported for removal, not converted.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`)
and start a new session.
