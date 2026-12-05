---
name: instruction-creator
description: Writes instruction files — decide where the rule belongs, confirm it is new, write it testable, register it, wire its trigger. Use this skill whenever you write or change a rule or an instruction file, and before adding any new rule to a repository.
---

# Instruction Creator

Creates and maintains **normative** files: rules an agent must obey. It writes nothing
else.

## Procedure

1. **Decide where the rule belongs.** Ask: *is this true beyond one repository?*
   * **Yes** — it is a convention. It belongs in a skill, changed in that skill's own
     source repository through its normal plan and release. Never in a copy inside the
     repository you are working in.
   * **No** — it is a fact about one repository. It belongs in that repository's agent
     docs, placed as the `agents-memory` skill directs (a domain doc for a rule, a
     repository procedure for a step-by-step task).
2. **Confirm it does not already exist.** Search the installed skills and the
   repository's agent docs. If something already covers the subject, extend that file —
   **but only when the extension shares that file's subject** (step 3). A new rule about a
   new topic is a **new file**, whatever the old file happens to mention nearby.
3. **Write the file.** **One topic**, one `#` H1, and only what belongs to that topic.
   Rules in the imperative and testable: a reader must be able to tell whether they
   complied. Replace "should generally" with the actual condition. Frontmatter is below.
4. **Wire its trigger.** A skill's trigger is its `description` — say when to use it, in
   words a client can match. A repository rule is linked from that repository's
   `AGENTS.md` and related agent docs, as the `agents-memory` skill directs.
5. **Commit** the rule together with the `AGENTS.md` and `.agents/` updates it needs.

## Frontmatter: `name` and `description`, and never a version or an author

For a skill, the frontmatter is `name` and `description` and nothing else:

```yaml
---
name: one-kebab-case-name
description: What it covers, and when it applies — one or two lines.
---
```

For a repository's agent doc, the `agents-memory` skill gives the frontmatter. In
neither case does a file carry `version` or `author`.

**No `version`. No `author`.** Those keys were carried from the served-set model, where a
file's version told a consumer which release it had adopted. That model is gone, so they
were 30 identical `1.0.0` stamps that had never once been bumped — **a version that never
changes records nothing but the day it was written.** Removed from every file in
`.agents/` on 2026-10-04.

Three reasons they are worse than useless here:

**They cannot be maintained honestly.** Every one was `1.0.0` while the files changed
substantially beneath them, which is the exact failure a version number exists to prevent —
a `1.0.0` that means nothing is worse than no number, because something reading it trusts
it. And every version bump needs the owner's approval, so keeping them would mean either
gating every substantive edit or leaving them permanently stale.

**`author` is noise for a single-author workspace.** `LXAgents` on 29 files and `RBZagan`
on one recorded who typed the first version of a file, which stops being true the moment the
file is edited — and **every one of them has been edited since.** There is no version
control at the root to recover the authorship.

**There is no consumer to serve.** A version is a claim made to someone downstream. There
is no downstream.

**What still matters is provenance, and it is recorded elsewhere** — in version
control, and in the repository's history entries. A file's history is not a frontmatter
key.

**Do not reintroduce either key** to record that a file changed. If a change is worth
announcing, that is a history entry or a release note, not a number in a header.

## One file holds one subject

This is the rule the rest of this creator exists to enforce, and it is worth being exact
about, because two defensible-sounding instincts pull against it.

**A file holds the information that belongs to its own subject, and nothing else.** Not a
related section, not a shared preamble, not a copy of another rule for convenience. If the
content belongs to a different `name`, it belongs in a different file.

**New scope means a new file.** If a rule you are about to add does not share the file's
`name`, it is a new file — regardless of how close the subject feels. The test is the
heading, not the topic area.

The two instincts that pull against it:

**"This would duplicate what's already there."** Sometimes. A rule that reads as a
near-duplicate but has a different subject is not one. **Duplication is the lesser problem
here**, and this workspace has the receipts: a block copied into six creator files on
purpose, registered as an allowed exception, and then drifted into a claim about a server
that no longer existed — six identical copies, all wrong in the same direction, because
nobody edits six places when one rule changes. **A fact is stated in the file that owns it.
Another file that needs it states the one fact in a sentence of its own, or names the skill
that owns it — never copies its procedure.**

**"It makes this file unusable on its own."** Each skill must be usable on its own. That is
not licence to carry a neighbour's procedure. A creator that
also carried the commit format, the session-link rule, the placement mandate, and the
discovery gate was 85 lines of somebody else's rules wrapped around 45 lines of its own —
and the part an agent actually needed was the smaller share. **State the one fact you
need, in a sentence, and stop.**

## What this creator refuses

* Writing documentation into an instruction folder, writing state, or writing a plan —
  those belong to other creators, and a plan is written before this creator runs.
* Putting rules in `AGENTS.md`. It is a summary and an index.
* Appending a rule to a file whose `name` it does not share. **That is a new file.**
* Adding a `version` or an `author` to frontmatter. **`name` and `description` only.**
* **Copying another file's body** so this one reads on its own. State the one fact you
  need, not the procedure around it.
* **Copying a skill's, plugin's, or MCP server's content into a repository as a rule.**
  Name the skill instead; the `agents-memory` skill forbids the copy.

## Where this applies

The branch, commit, and pull request conventions are written
for a repository with a default branch. **The root here has no git at all**, so there is no
branch to create and no commit to make — the root work is written directly and recorded in
its agent docs. The conventions apply inside `orgs/{org}/{repo}/`.
