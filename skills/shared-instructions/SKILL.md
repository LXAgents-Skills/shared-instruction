---
name: shared-instructions
description: The always-on task and git workflow mandate — what applies to every request without a trigger, and the three permission gates (plan, pull request, merge). Use this skill for every request that will write a file, commit, or change state, before the first change.
---

# Shared Instructions

The always-on mandate: what applies to every request that changes something, and the
three permission gates. The conventions it names are skills in this same plugin; a
repository uses them where they are installed and never copies them in.

## A. Where conventions live

The organization's conventions are **skills**, installed once per client and read where
they live. A repository does not hold a copy of them, a list of them, or a summary of
them — not in `AGENTS.md`, not under `.agents/`, not in a wiki page. A copy drifts from
the original, and the next agent obeys the stale copy.

A repository's own `AGENTS.md` and `.agents/**` describe that repository only, and the
`agents-memory` skill owns them.

*"Is this true beyond this repository?"* is still worth asking of a rule. If yes, it is a
convention and belongs in a skill; if no, it is a fact about the repository and belongs in
its agent docs.

## B. Changing a convention

A convention changes in the skill that owns it, in the skill's own source repository,
through that repository's plan, pull request, and release — never by editing a copy in
the repository you happen to be working in.

The quality bars are the real constraint:

* A rule you **notice is missing** is still proposed to the owner, not written. Editing a
  rule that exists is ordinary work; inventing a new one is gated.
* Shape: every skill carries `name` and `description` frontmatter and covers one subject.

## C. The always-on mandate

Everything in this section applies to **every** request, automatically. There is no trigger
phrase and no opt-in. A user who says only "fix the typo" has still asked for the procedure
below; silence is not an exemption, and neither is the size of the change.

This section is the **mandate**, not the procedure: it says what must happen on every
request, not how.

On every request you must:

* Read the repository's agent docs as the `agents-memory` skill directs.
* **Write a plan, and make sure `{HOME}/.agents/plans/` exists** before any task that changes
  something, however small.
* Refine the requirements and put the plan in front of the user **before** writing a file
  or changing state.
* Wait for the user to **approve** that plan before writing a file, creating a branch, or
  changing state.
* Break the work into tasks and present the list before starting — the record rides in task 1's first
  commit. A release is a separate task, only when the user asks for it.
* Write the task record **before** the work, and append each task's entry as that task
  lands.
* Isolate each task on its own branch — one task, one branch, never two on one.
* Ask before opening a pull request, and ask again before merging one.
* Propose any instruction you think should exist — never write it yourself.
* Stop and write a diagnostic report the moment this workflow is bypassed despite
  activation having run.

**The gates are not trigger-gated; the procedures are.** Most conventions fire on a
trigger — the code procedure when code is written, the pull request procedure when one is
opened — and each skill's description carries its trigger. What is
*not* trigger-gated is the part that has to stand before the work starts: the gates in §D
apply from the first message of every request.

The distinction is the whole design. A permission gate first read at the moment you are
about to write a file has already failed; a branch-naming procedure read at the moment you
name a branch has not. So the cheap, always-true half applies from the start, and the
expensive, sometimes-needed half is loaded when its trigger fires.

The discovery protocol is the sharpest case. Its trigger would fire only once you had
already recognised a finding for what it is — the point at which writing the rule yourself
is one edit away. Its gate therefore stands from the start of every request, including the
request that never mentions rules at all.

**Four procedures are mandatory in every repository:** `plan-creator`,
`branching-strategy`, `commit-conventions`, and `discovery-protocol`. Their triggers are
not optional.

All four run on **every task the user gives**, read from where they are installed each
time, never recalled from memory or from a summary. `discovery-protocol` is active from the
first message to the last; the other three run in a fixed order:

1. `plan-creator` when the task arrives;
2. `branching-strategy` while the task list is written, to name every branch in it;
3. `commit-conventions` once the plan is approved, before the first change.

## D. The three permission gates

All three are explicit-consent gates, and each is satisfied by permission the user has
already given — for this task or as a standing instruction. Once given, do not ask again.

* **Approving the plan.** Present the task list, then ask, and wait for a yes. Until it
  arrives, write no file, create no branch, and run nothing that changes state. Reading and
  searching to *build* the plan are not gated.
* **Opening a pull request.** Ask, and wait for a yes.
* **Merging a branch or a pull request.** Ask, and wait for a yes. Never merge on your own
  initiative, and never enable auto-merge unless you were asked.

**No gate is satisfied by inference.** A detailed request is not an approved plan, finishing
the work is not permission to open anything, and a green pipeline is not permission to merge
it.

The name `shared-instructions` is kept because earlier references point to it. The content
is the always-on mandate, and that is what it is about.
