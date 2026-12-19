---
name: directories
description: The placement authority for files the agents-memory skill does not own — the human wiki/, release logs under wiki/logs/{Major}/{Minor}/{Patch}/, the untracked working plan, and the algorithm for placing any new file. Use this skill whenever you decide where a new file or folder goes, or which documentation tree a page belongs in.
---

# Directory Architecture

This skill decides where a new file goes in a repository, for every path the
`agents-memory` skill does not own. It does not repeat that skill's rules: where a
question is about `AGENTS.md` or `.agents/**`, use the `agents-memory` skill and stop
reading here.

## A. Who owns which path

| Path | Owner |
|---|---|
| `AGENTS.md` and everything under `.agents/` that git tracks | The `agents-memory` skill (plugin `lxagents-memory`). Its layout, naming, frontmatter, links, state, history, and decisions apply as written. This skill adds nothing to them. |
| `{HOME}/.agents/plans/{plan-id}/` | The working plan, outside every repository. The `plan-creator` skill owns its shape. |
| `wiki/{folder}/{file-name}.md` | Human documentation. §B. |
| `wiki/logs/{Major}/{Minor}/{Patch}/` | Release notes. §C. |
| `README.md`, `LICENSE` | The repository root. `README.md` is the human entry point and links into `wiki/`. |
| Everything else | The repository's own code layout: source, tests, configuration, scripts, manifests. |

Whether a folder gets an `AGENTS.md` and `.agents/` at all, for example a workspace
folder that holds several repositories, is also the `agents-memory` skill's decision.

## B. `wiki/` — human documentation

`wiki/{folder}/{file-name}.md`: plain Markdown, no frontmatter, written for people —
contributors, users, reviewers. `README.md` links the pages a reader needs.

| Folder | Holds |
|---|---|
| `information/` | What the project is, architecture, features, concepts. |
| `environments/` | Local setup, environment variables, containers, CI. |
| `guides/` | Task-oriented how-tos for people. |
| `reference/` | Commands, config keys, API surface, schema. |
| `security/` | This repository's own security model — trust boundaries, attack surface, posture. |
| `logs/` | Versioned release notes — the one folder with extra depth (§C). |

The table is a baseline, not a closed set. When no folder fits, create one: lowercase
kebab-case, a plain topic noun (`integrations/`, `operations/`).

**The audience test — apply it before writing any page:**

* Would a human contributor or user read this to understand or use the project? It goes
  in `wiki/`.
* Does it exist only so an agent behaves correctly in this repository? It is agent
  documentation, and the `agents-memory` skill places it.
* Both? Write the facts once, in `wiki/`. Never mirror a paragraph between `wiki/` and
  the agent docs: a duplicated fact goes stale on one side.

**One human documentation tree.** A repository has `wiki/`, or an established `docs/`
that predates it — never both, and never a second human wiki beside the first.

## C. `wiki/logs/{Major}/{Minor}/{Patch}/` — release notes

One folder per released version, by its full `Major.Minor.Patch`, holding that release's
`CHANGELOG.md`: `wiki/logs/1/4/0/CHANGELOG.md`, never `wiki/logs/v1.4.0.md`. A new
folder here is a version claim and needs the user's approval like any other version
change. The `changelog-creator` skill owns what goes inside it.

## D. Placement algorithm

1. **Is the path `AGENTS.md` or under `.agents/`?** Use the `agents-memory` skill. The
   only exception is the working plan under `{HOME}/.agents/plans/`, which is not in a repository and is the `plan-creator` skill's.
2. **Is it release notes?** `wiki/logs/{Major}/{Minor}/{Patch}/` (§C).
3. **Is it documentation?** Apply the audience test (§B). Human documentation goes in
   the `wiki/` folder whose topic actually contains the subject.
4. **If nothing fits, do not force it into the closest folder and do not rename the file
   to pretend it fits.** Create a folder that fits (§B).
5. **Is it code, configuration, a test, or an executable helper script?** It follows the
   repository's own layout — a script goes where the repository keeps its scripts, never
   under `.agents/`.
6. **One subject per file, and the subject matches the filename.** Extend an existing file
   only when the new text shares its subject; a rule that applies across several topics is
   its own file, linked from the files it affects.
7. **No loose pages at the root of `wiki/`.** Every page sits inside a folder.

## E. What is never placed in a repository

* **An external MCP server, plugin, skill, or marketplace**, or a copy, summary, or
  record of one. Use it as it directs while you work; do not install, vendor, or
  document it in the repository. The `agents-memory` skill states this rule, and the
  `skill-creator` skill covers how to work with such a tool.
* **A second copy of a convention.** A convention that lives in an installed skill is
  read from that skill, never pasted into the repository, where the copy would drift.
