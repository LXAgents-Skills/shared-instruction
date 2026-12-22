---
name: commit-conventions
description: Conventional Commits for commit messages — format, scope, body, the no-session-trailer rule, and what rides in the same commit. Use this skill every time a plan is approved, before the first change of the work, and check each commit message against it as you write it, in any repository, even for a one-line change.
---

# Commit Conventions

## Format

```
type(optional scope): description
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`,
`chore`, `revert`, and `release`.

`release` is for the release commit alone: the squashed commit of a `release/{version}`
branch, with the version as its description and no scope, such as `release: 1.2.0`. A
squash merge adds the pull request number: `release: 1.2.0 (#42)`. It is not a Conventional
Commits default type, so a repository whose commit linter checks types adds `release` to its
list. The pull or merge request that carries the release is titled `Release 1.2.0`, a plain
title with a capital R; only the commit is `release: 1.2.0`, so set the squash subject
yourself rather than accept the title as the commit message.

Scope is a module or subsystem: `docs(wiki):`, `feat(auth):`, `chore(deps):`,
`fix(registry):`. A `release` commit has none.

## Subject

* Imperative mood — "add", not "added" or "adds".
* Plain text. No links, no issue-tracker IDs, no emoji.
* No trailing period.
* Specific. "update files" describes nothing.

## Body

Optional. Short bullets explaining **what** and **why** — not how, the diff shows how.

## No session links, no session trailers

Not in the subject, not in the body, not as a trailer. A session link is any URL or
identifier that resolves to one particular conversation, session, run, or trace. If your tooling
appends one by default, **strip it before committing**. A `Co-Authored-By:` line naming a
tool or model is fine; a line carrying a session identifier is not.

## Granularity

* Commit each logical change, or each group of genuinely related changes.
* **Never batch a whole session into one commit.**
* **Never batch a whole task into one commit either.** A pull request normally holds several
  commits, one per logical change (for example: remove the old code, move the content, add the
  manifests, update the docs). A pull request with a single commit is right only when its task
  really is one logical change, such as a release-notes-only release.
* Review the diff before every commit.

## What rides along

`AGENTS.md` and `.agents/` updates ship in the **same commit** as the change they
describe, never in a follow-up commit. A commit that adds a file and leaves its agent docs
for later has left the repository inconsistent.

## Worked example

```
feat(registry): load instruction content once at boot

- read every markdown file under content/ into a frozen registry so all
  sessions share one immutable copy
- hash each normalized body with sha256 so the duplicate audit can compare
  a consuming repository without re-reading the set
- fail fast when a file is missing frontmatter, rather than serving a
  resource an agent cannot route on
```

## This format is for commits only

**Pull request titles use a different format** — plain, human-readable, never a
Conventional Commit prefix.
