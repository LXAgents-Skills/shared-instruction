---
name: changelog-creator
description: Maintains wiki/logs/{Major}/{Minor}/{Patch}/ release notes — the version directory shape, the changelog sections, and the digest cut at each release. Use this skill whenever you record a release or write a CHANGELOG.md under wiki/logs/, including the release task at the end of any plan, even if the user only says ship it or bump the version.
---

# Changelog Creator

Creates and maintains files under `wiki/logs/`, in whichever repository the change landed
in.

## Path shape

```
wiki/logs/{Major}/{Minor}/{Patch}/{file-name}.md
```

Examples: `wiki/logs/1/0/0/CHANGELOG.md`, `wiki/logs/1/0/1/CHANGELOG.md`,
`wiki/logs/1/1/0/CHANGELOG.md`, `wiki/logs/2/0/0/CHANGELOG.md`.

* **Numeric directory segments only** — no `v` prefix, no zero padding. The git tag for the
  same version does carry the `v`: `v1.0.0`.
* The directory shape exists so a version can hold more than one document. `CHANGELOG.md`
  is the default; `MIGRATION.md`, `BREAKING.md`, `UPGRADE.md`, and `NOTES.md` may live
  beside it in the same version directory.

## `CHANGELOG.md`

Sections, in this order, omitting empty ones: `Added`, `Changed`, `Deprecated`, `Removed`,
`Fixed`, `Security`. Include the release date and a one-line summary at the top.

## Creating a version directory requires user approval

A new version directory **is** a version claim, so it is gated exactly like bumping
`package.json`. Ask which
version applies before creating it, and wait.

## Never rewrite a release

Never edit a released version's log to change history. Corrections go in the next version's
log. Never re-tag, never delete a version directory.

## Releasing a change that alters behaviour

An entry that changes what an agent must do **names what a reader has to do about it** —
nothing, re-read a file, or drop something they had been relying on. A reader picks the
change up on their next read, so the entry is the only notice they get.

For a repository whose product other repositories read — a skill or plugin, a library —
the entry is the notice every consumer gets, so the line saying what they must do is
required.

## The release's history entry

The agent-facing record of the same release is a history entry in the repository's agent
docs, written. The changelog is for people; the
history entry is for agents. Write both from the same facts, and never copy one into the
other. Strip any session link rather than carrying it into either.

## Where this applies

The branch, commit, and pull request conventions are written
for a repository with a default branch. **The root here has no git at all**, so there is no
branch to create and no commit to make — root work is written directly and recorded in
its agent docs. The conventions apply inside `orgs/{org}/{repo}/`.
