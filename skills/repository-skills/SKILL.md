---
name: repository-skills
description: The shape of a repository's own skills - one real skill folder per procedure at .agents/skills/{skill-name}/SKILL.md, written only for that repository and unusable in any other, loaded only when it is named. Use this skill before you write anything into a repository's .agents/skills/, and whenever you create, convert, rename, move, or review a file there, or decide whether a procedure belongs there or in a shared skill plugin; it forbids copying any plugin skill there.
---

# Repository Skills

A repository's own procedures are skills: **one folder per procedure, at
`{repo}/.agents/skills/{skill-name}/SKILL.md`**, in the same shape as a published Agent
Skill. Each one is specific to its repository, cannot be used in another repository, and is
read only when something names it. Where `.agents/` lives and how the rest of it is kept is
the `agents-memory` skill's subject; this skill owns what goes inside `.agents/skills/`.

## What belongs here (strict)

A repository skill is a procedure that **only works in this repository**: it runs this
repository's scripts, edits this repository's paths, follows this repository's release
steps.

**The test:** could the procedure run unchanged in another repository? If yes, it is not a
repository skill.

| The procedure | Where it goes |
|---|---|
| Uses this repository's own scripts, paths, manifests, or release steps | `.agents/skills/{skill-name}/SKILL.md` here |
| Is true in any repository (a convention, a git workflow, a document format) | A skill in a skill plugin. Propose it to the owner; never write it here. |
| Is the content of an installed skill, plugin, or MCP server | Nowhere in the repository. Use it where it is installed. |

**One responsibility per skill (SRP).** A skill is one procedure with one trigger. A file
that covers two procedures, such as validating and releasing, is two skills in two folders.
Create as many skill folders as the procedures need; never group them under another
folder.

## Never a copy of a plugin skill (strict)

Never copy, paraphrase, summarize, excerpt, or adapt the content of an installed or
published skill, plugin, or MCP server into `.agents/skills/` — not renamed, not reworded,
not "localized" for this repository. A copy drifts from the original, and the next agent
obeys the stale copy instead of the live skill.

A repository skill may name a shared skill at the step where it applies ("then read the
`commit-conventions` skill"), and never restates it.

**Before writing a repository skill, check for overlap:**

1. List the installed skills by name and description: the client's skill list, or the
   `name` and `description` lines of every installed `SKILL.md`.
2. If an installed skill covers the procedure's subject, write nothing. Name that skill
   where the repository needs it (`AGENTS.md`, or the step of another repository skill).
3. If an installed skill covers part of it, write only the part that is specific to this
   repository, and name the installed skill for the rest.
4. Never give a repository skill the name of an installed skill.

## Shape

```text
.agents/skills/
  {skill-name}/
    SKILL.md            required
    references/         optional: long material SKILL.md points to
    scripts/            optional: helpers SKILL.md runs
```

- **One level.** No group folders between `skills/` and the skill folder. The folder name is
  the skill name: lowercase kebab-case, at most 64 characters, unique in `.agents/skills/`.
- **Frontmatter** on line 1, with the keys a published skill allows:

  ```yaml
  ---
  name: {skill-name}
  description: {what the procedure does, in this repository}. Use it only when {who or what names it}.
  metadata:
    tags: agents/skill area/{area}
    updated: "{YYYY-MM-DD}"
  ---
  ```

  `name` equals the folder name. `description` is one line, at most 1024 characters, with
  no angle brackets. Any other key goes under `metadata`.
- **Body**, in this order: a one-line purpose, `## When to Use`, `## Prerequisites` (if
  any), `## Steps` (numbered, with exact commands), `## Verification`. Every command exists
  in this repository or is the standard invocation of a tool it uses.

## Loaded only when named

No client discovers `.agents/skills/` on its own, and none should. A repository skill is
read when one of these names it:

- the user;
- the repository's `AGENTS.md`, whose Skills section links each `SKILL.md` with when to use it;
- another agent doc in the same repository, by relative link.

So:

- Never register a repository skill with a client or plugin (`.claude/skills/`, a plugin's
  `skills/`, a marketplace). Registered, it would trigger in other contexts.
- Link to it by relative Markdown path, `[Validate the Plugin](.agents/skills/validate-plugin/SKILL.md)`
  from `AGENTS.md`, or `[Validate the Plugin](../skills/validate-plugin/SKILL.md)` from
  another `.agents/` folder. A link by file name alone cannot work: every one is `SKILL.md`.

## Converting the older layout

A repository that still has `.agents/skills/{group}/{file-name}.md`:

1. Check each file against *What belongs here* and *Never a copy of a plugin skill*. A file
   that restates an installed skill is not converted: report it to the owner as a finding
   to remove, and propose moving anything else reusable to a skill plugin. Delete nothing
   without the owner's approval.
2. Move each file to `.agents/skills/{file-name}/SKILL.md` with `git mv`, and split any
   file that covers more than one procedure into one folder each. Remove the empty group
   folders.
3. Rewrite the frontmatter: `name` becomes the folder name, the old title becomes the first
   heading, `tags`, `related`, and `updated` move under `metadata`, and the description
   ends with when it is used.
4. Update every link to the old path, in `AGENTS.md`, `.agents/**`, scripts, and validators.
   A validator that requires unique file names under `.agents/` must exempt `SKILL.md`.
5. Run the repository's validator.
