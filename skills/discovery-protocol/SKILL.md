---
name: discovery-protocol
description: How to handle a rule you think should exist — propose it, never self-apply it; what is gated, and where the canonical block is copied. Use this skill on every task the user gives, from the first message, and whenever you notice a rule that should exist or are about to add one to an instruction file or a repository skill.
---

# Discovery Protocol

This is the single source of truth for how an agent handles a rule it thinks should
exist. It is its own file because it is a cross-cutting process rule: it belongs to no
single topic, and pasting it into a file about some other subject is exactly the
mistake the one-subject-per-file rule forbids.

## A. The canonical block

Every other copy of this block is made from the one below. It is reproduced verbatim.

```
## Discovery Protocol

While working, if you notice an instruction worth adding — a new rule, or new
content for an existing instruction file — do NOT create or edit it yourself.
Collect the findings, and when the task is done present them to the user:

* one finding per message block, each in its own code block;
* state the target — a shared skill (a convention true beyond this repository,
  changed in that skill's own source repository), a repository skill (a procedure
  for this repository only, at `.agents/skills/{skill-name}/SKILL.md` in the shape
  the `repository-skills` skill gives), or this repository's agent docs;
* include the proposed file path, `name`, `description`, and the full proposed
  body;
* explain in one line why it is worth adding.

Ask the user and wait for their answer before writing anything a finding proposes.
Then create only the findings they selected. Never batch-apply, never apply silently.

**Scope of this gate:** it covers instruction files — skills, and the rules
in a repository's agent docs. Human documentation under `wiki/` may be written
when the facts are real and verified. Keeping `AGENTS.md` and `.agents/**`
accurate after a change is part of every task, as the `agents-memory` skill
directs, and is not gated.
```

## B. Choosing the target

Ask one question: *is this true for more than this repository?*

* **Yes → a skill.** Name the skill that should own it, or propose a new one. It is
  changed in that skill's own source repository, never copied into the repository you
  are working in.
* **No, and it is a procedure → a repository skill**, at
  `.agents/skills/{skill-name}/SKILL.md`, in the shape the `repository-skills` skill gives:
  one procedure, usable in this repository only.
* **No, and it is any other fact or rule → this repository's agent docs**, at the path
  the `agents-memory` skill gives.

## C. What counts as a finding

* A rule that does not exist yet.
* A rule that exists but is wrong, stale, or contradicted by how the repository
  actually works.
* A missing folder or `{type}`.
* A convention the codebase clearly follows that nothing has written down.
* A local override that has outlived its reason and should be dropped.

A one-off preference the user stated for a single task is **not** a finding. Neither
is a duplicate you spotted in passing — that is a duplicate audit, and it runs only
on request.

## D. What is gated and what is not

| Target | Gated? |
|---|---|
| Skills, repository skills, and new or changed rules in a repository's agent docs | Yes — propose, ask, wait for selection. |
| Keeping `AGENTS.md` and `.agents/**` accurate — state, history, decisions, links | No — the `agents-memory` skill requires it in every task that changes the repository. |
| `wiki/` | No — write when the facts are real and verified. |

## E. How to present findings

At the end of the task, not mid-flow. One code block per finding, never bundled into a
single block, never applied first and reported after.

The exception: if a finding **blocks** the current task — you cannot proceed correctly
without deciding it — say so and ask immediately instead of waiting for the end.

## F. Where the block lives, and why it is not copied

**There are no copies.** The gate is stated here, and every file that needs it links to
this section rather than reproducing it.

This section used to register seven verbatim copies as "a deliberate, listed exception"
to the facts-live-once rule, on the reasoning that an agent opening only a creator should
still see the gate. **Those copies were deleted**, and the exception with them. The gate
lives in this skill, whose trigger fires on every finding, and it is not pasted into a
repository's `AGENTS.md` either — a copy there drifts like any other.

The evidence for removing them: six byte-identical copies of an 85-line block all still asserted a connector that had
already been retired, because nobody edits six places when one rule changes. **A copy of a
rule outlives the rule it copies**, and the copies were wrong in the same direction at the
same time.

**The correct way to make a gate unavoidable is routing, not duplication.** Give the rule
one home with a trigger that fires when it is needed, and name that home from everywhere
else.
