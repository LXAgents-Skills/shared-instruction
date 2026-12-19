---
name: versioning
description: Never bump a version on your own initiative — what counts as a version carrier, how to propose a bump, and why instruction files carry no version at all. Use this skill every time before you touch anything that carries a version number, or when a change might deserve a bump.
---

# Versioning Rules

**Instruction files and agent docs are not versioned.** No `version`, no `author`, no
stamp of any kind in a skill's or an agent doc's frontmatter. A skill carries `name` and
`description`; an agent doc carries its own frontmatter, not a version.

That is the whole rule for those files. Everything below governs **a real project that
carries a version** — a `package.json`, a released library, a plugin, a deployed service.

## Never change a project version on your own initiative

Always ask the user first, and wait for an explicit answer. A version is a claim made to
everyone downstream; it is not a housekeeping detail.

## What counts as a version carrier

A file that carries a version a **consumer depends on** — one where an old value still
works, or where a wrong value breaks an install:

* `package.json`, `pyproject.toml`, `Cargo.toml`, `pom.xml`, `gradle.properties`,
  `composer.json`, a plugin's `.claude-plugin/plugin.json`
* a `VERSION` file, a `__version__` constant, a `version` field in a chart or manifest
* container image tags, git tags, release drafts
* **a new `wiki/logs/{Major}/{Minor}/{Patch}/` directory** in a project repository —
  creating that directory *is* a version claim, so it is gated exactly like the rest

**A field nobody reads is not a version carrier.** That is the test, and it is why
`version: 1.0.0` in an instruction file was never one: no consumer ever resolved against
it, so bumping it would have been theatre. Thirty such stamps sat at `1.0.0` through every
substantive rewrite of the files holding them.

## Why a single instruction file carries none

A version earns its cost by telling a consumer what changed. No consumer resolves against
one file; when skills ship, the plugin that ships them carries the version.

* **Nothing depends on it.** A consumer reads the file it has, as a whole.
* **Nothing can recover it.** The root is not a git repository, so a version number is the
  only history a file would appear to have — and it would be a false one.
* **It cannot be kept true.** `versioning.md` gates every bump behind approval. Keeping
  honest stamps would mean gating every substantive edit to a rule file, or accepting that
  `1.0.0` has meant nothing for months.

**A version that never changes records nothing but the day it was written.** Removed from
all 30 files on 2026-10-04, along with `author` for the same reason — one workspace, many
editors, no version control to recover who wrote what.

**Do not reintroduce either key** to record that a file changed. What is worth recording
belongs in the repository's history entries —
where it says what happened rather than implying a number moved.

## How to propose a bump

For a real version carrier, stop and present:

1. The current version, and where it is recorded.
2. The proposed version.
3. Which of major / minor / patch, and why.
4. Every file that would change.
5. What consumers must do: nothing, re-read a file, or drop something.

When a release spans several repositories, each has its own version: read each repository's
latest version, branches and tags separately, and propose each bump on its own unless the
user asks for one coordinated version. Never assume a repository starts at `0.0.0`, and never
reuse or overwrite a released version.

The release task of a plan carries this proposal in the plan itself, and the user's approval of
the plan approves the version. A git tag for it is `v{version}`, with the `v`: `v0.0.0`,
`v1.0.0`, `v1.258.0`.

Otherwise, wait. Do not stage the change "ready to go" — a staged bump is a bump.

**Patch** changes no behaviour. **Minor** adds a rule or a file. **Major** breaks an
existing convention — renames a file, changes a `name`, removes a rule something relies on.

## Never rewrite a release

* Never re-tag an existing version.
* Never edit a released version's log to change history. Corrections go in the next
  version's log.
* Never delete a version directory.

These apply inside a project repository, where a release exists. The root has no version
and no `wiki/logs/`, so it has nothing to re-tag.
