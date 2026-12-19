---
name: branch-and-commit
description: The standing branch-and-commit loop — always active, so the user never has to restate the convention. Use this skill whenever you are about to run the whole branch, commit, push and pull request loop as one procedure.
---

# Branch and Commit

**This applies to every task in every repository that uses this instruction set. Assume
it is always active; the user does not need to repeat it.**

## The loop

1. Confirm which project folder you are in, and say so before starting. The root is
   not a project — branches, commits and pull requests apply inside a project folder
   only.
2. Confirm **Goal / Objective / Detail**: the outcome wanted, the checkable result that
   means done, and the constraints.
3. Read the repository's agent docs as the `agents-memory` skill directs, and check
   `.agents/state/open-work.md` for prior state on this work.
4. Split the request into ordered tasks and get the list confirmed. **Task 1 is always
   the task record. Task `n` is always the release. The work goes between them.**
5. Create **one branch per task**. Ask the user whether the work is a chain or independent;
   if they cannot answer, continuous work is a chain and anything else is independent. In a
   chain, stack in order: task 1 from the default branch, task `k` from task `k-1`.
   Independent tasks each branch from the default branch. Task 1's branch is `plan/{slug}`. The release task's branch is
   `release/{version}` (for example `release/1.0.0`), written once the owner has approved the
   version.
6. **Task 1: write the confirmed list to a history entry,
   `{repo}/.agents/history/{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md`, and its in-flight item to
   `.agents/state/open-work.md`, before any of it is built.** Leave its `PR` column empty;
   task `n` fills it.
7. Work tasks `2…n-1` strictly in order.
8. Update `AGENTS.md` and every `.agents/` file the task made inaccurate.
9. **Append this task's own entry to the task record, in the same commit as its work** —
   one `### Task k — {branch}` heading each, never batched at the end.
10. Commit each logical change in the `commit-conventions` format.
11. **Strip any session trailer or footer your tooling appended** — before the commit, and
    before the post.
12. Push every branch with `git push -u origin {branch}`.
13. Open one pull request per branch, with a plain human-readable title and an
    Overview / Added / Modified / Deleted / Summary body. In a chain, each targets the branch
    before it; independent ones target the default branch. Then, in a chain, **edit task
    1's pull request body to carry the whole chain** — it is the record, so its pull
    request is the index of the work. A body edit, never a commit: pushing to branch 1
    here invalidates every branch above it.
14. **Ask the user before merging.** Wait for an explicit yes.
15. Merge a chain in order `1…n` (independent pull requests in any order), deleting each branch as it merges, then confirm the default
    branch holds the final branch's tree (`git diff --quiet {final-branch} origin/{default}`), because a
    squash merge leaves no ancestry to check.
16. In the release task, fill the record's `PR` column, remove its open-work item, and
    update `.agents/state/project-status.md`.
17. Present any rule you noticed but must not self-apply at the end, one block per
    finding.

## Branch names and commit messages

This loop does not restate them. Read the `branching-strategy` skill at step 4, while the
task list is written, and name every branch by it. Read the `commit-conventions` skill
after the list is confirmed and before step 5, and check every commit at step 10 against
it. **Never commit to the default branch.**

## Standing constraints

* **No session links** in a commit, trailer, branch, tag, pull request, or comment —
  strip whatever the tool adds by default.
* **Pull request titles are human-readable**, never `feat:` / `fix:` / `chore:`.
* **`AGENTS.md` and `.agents/` updates ship in the same commit** as the change they describe.
* **A rule true beyond this repository gets proposed, not written** — and when accepted it
  goes into the skill that owns it, never into a copy here.
* Anything you noticed but must not self-apply is presented to the owner as a proposal.
