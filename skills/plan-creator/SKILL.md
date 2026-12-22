---
name: plan-creator
description: What a task becomes — plan, record, branch, release — plus intake, the plan gate, the record, the release task and tag, stacked branches, the fixed order of plan, branch names and commit format, and the working plan kept outside every repository at {HOME}/.agents/plans/{plan-id}/. Use this skill every time the user gives you a task that will change a file, a branch, or any state, before any file is written or any branch is created, even for a one-line change and even when the user never asks for a plan.
---

# Plan Creator

Three subjects, because a plan is not a thing that appears on its own. First, what a
request taken in deliberately *becomes* — four artifacts, three of which outlive the work.
Then the procedure that produces them: split into tasks, gated on the user's approval,
stacked on branches. And the untracked checklist the work is tracked against while it
runs. This file carries all three: **§What a request becomes** is the shape, **§A–§F are
the workflow**, and *The working plan* is what the creator writes.

This file used to be two — `planning/task-workflow.md` carried the shape and this one the
procedure, and the two overlapped at `3.0.0` without either saying so. They are one file
again, because a request's shape and the procedure for producing it are the same subject.

**The creator writes the plan and nothing else.** The record, the agent docs, `wiki/`,
and the work itself belong to others: the repository's agent-docs rules own `AGENTS.md` and `.agents/**`. The workflow says when those happen and
in what order; it does not perform them. The record's shape is given in §B and §E.

## The three steps, in a fixed order

Every task the user gives runs three steps, always, in this order. None of them is
optional.

| When | Step | Why then |
|---|---|---|
| The user gives a task | Plan (this skill) | The plan is the first thing the task produces. |
| While writing the task list, before it is presented | Name every task's branch: `{type}/{primary-noun}`, lowercase kebab-case, never a tool-preset prefix or a session identifier | Every task row carries its branch name, so the names are decided inside the plan, not when the branch is created. |
| After the plan is approved, before the first change | Check commit messages: `type(scope): description`, imperative, no session trailer | The work produces commits from its first task; the format is applied from the first one, not recalled at the moment of committing. |

Apply each step at that point, every time, from the current rules rather than from memory.

The workflow is not opt-in and needs no trigger phrase: it runs on every request. What
follows is the procedure.

The plan this describes lives **in the user's home folder, outside every repository**, at
`{HOME}/.agents/plans/{plan-id}/` (`%HOME%` on Windows, `$HOME` elsewhere) — never
published, never shared, never committed, because no repository contains it.

---

# What a request becomes

Four artifacts, and only one of them is disposable. Read this before the workflow: the
workflow below is the procedure that produces them, and a step that names an artifact is
easier to follow once you know which one it is naming.

| Artifact | Tracked? | Lives in | Outlives the work? |
|---|---|---|---|
| **The plan** | No — it lives outside every repository | `{HOME}/.agents/plans/{plan-id}/` | No. Deleted or abandoned when the work lands. |
| **The record** | Yes | A history entry, `{repo}/.agents/history/{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md`, plus one item in `{repo}/.agents/state/open-work.md` while the work is in flight | Yes. It is the only account of what was agreed. |
| **The branch** | Yes | The repository's own git history | Yes. The diff is the work. |
| **The release** | Yes | The `release/{version}` branch and its `Release {version}` pull request, `wiki/logs/{Major}/{Minor}/{Patch}/`, and the tag `v{version}` | Yes. It is the notice a consumer gets. |

**Three of the four are tracked, and each of the three outlives the work.** That is the
whole reason for the shape: the plan is scratch, and the other three are what a reader of
the finished chain relies on. §B and §E enforce the invariants that keep them reviewable —
the record written before the diff exists, every task appending to it in its own commit,
and the release treated as a task rather than an afterthought — and those sections give the
reasoning. This table says only what each artifact is and where it goes.

Three of the four need a repository to exist in, and the plan does too: it lives in the
repository doing the work. **A workspace folder that only holds repositories holds none of
them** — whether it gets an `.agents/` at all is the repository's decision, and
it is not where the work lands — so work started there is planned in each repository it
changes, one plan and one record per repository.

# The workflow

## A. Intake — Goal, Objective, Detail

Before starting work:

1. Read the repository's agent docs, and check
   `{repo}/.agents/state/open-work.md` for an in-flight record that matches the request,
   so you **continue** rather than restart.

1b. **Make sure `{HOME}/.agents/plans/` exists.** Create it if it does not. The folder is
   authorized to be empty, and its absence is never a reason to hold the plan in context
   instead. This is step zero of every plan, and it comes before the questions in step 2 —
   the plan needs a home, and the home has to exist before the plan is written.

Then ask the user for three things, in one message:

- **Goal** — the outcome they want, and why it matters.
- **Objective** — the concrete, checkable result that means the work is done.
- **Detail** — constraints, scope boundaries, affected areas, and anything that must not
  change.

If the request already contains all three, do not ask again: restate your understanding
in a short block and continue. If the user declines to answer, state the assumptions you
will work under and get a yes before writing any file.

**Refine before you plan, and plan before you execute.** Restating a request is not the
same as refining it: name what will change, what will not, and what you are assuming
where the request is silent. Nothing is executed and no file is written until that
refinement and the task list in §B are in front of the user **and the user has approved
them** — the gate below.

## B. Split the request into tasks

Every request has the same shape. One slot is reserved and always last; the work goes
before it, and the first work task also carries the record.

| # | Slot | What it is |
|---|---|---|
| `1…n-1` | **The work** | One task per unit of work. **Task 1's first commit creates the task record**: the history entry `{repo}/.agents/history/{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md` — the confirmed task list, written *before* any of it is built — listed in the history index, with the in-flight item added to `{repo}/.agents/state/open-work.md`. There is no separate record branch. |
| `n` | **The release** | **Always present, even for one pull request, and even when the user did not ask for a release.** Cuts `release/{version}`, gathers the plan's pull requests into it, adds the version, the changelog, and the closing entry on the record, opens the `Release {version}` pull request, and, after it merges, tags `v{version}`. See *Releasing* below. **Its branch is strictly `release/{version}`.** |

**Every task list starts here, every time.** A single self-contained edit still gets a
plan — a list of one work task and the release. **STRICT RULE: The final task MUST be on branch `release/{version}`, and the plan MUST name the proposed version with its reason.** What does not get one is a request that changes nothing: read a file, answer a question, explain code. Any task that
writes a file, creates a branch, or changes state is planned, a one-line fix included; the
test is *does it change anything*, not *how much work*, and it is judged before starting.

- Split the work when the parts touch different areas, can be reviewed independently, or
  must land in a particular order.
- A single, self-contained piece of work stays a single work task. **Do not manufacture
  work tasks.** A one-item request is one task, and it still carries the record.
- **A change that spans repositories is always more than one work task** — one per
  repository, ordered by which one the others depend on, and the dependency named in the
  plan. There is no shared set that must land first: each repository's instruction set is
  its own, so the ordering is a fact about *this* change and not about the architecture.

Present the task list **before doing any work**, numbered `1…n`, each with:

| # | Title | Scope (one line) | Repository | Branch | Files / areas | PR |
|---|---|---|---|---|---|---|

Order by dependency: if task B builds on task A, A comes first. **Two tasks that touch
the same file are never independent** — sequence them.

### The plan gate

**Presenting the plan is not the gate — the user's approval is.** Wait for it. Until you
have it, do not write a file, create a branch, or run a command that changes state.

The point of the gate is that the user gets to read the plan and correct it while
correcting it is still free. A plan approved after the work exists is a review of a
diff, which is the thing this workflow is arranged to avoid.

**What counts as approval:**

- The user says yes, or approves the list as presented.
- The user edits the list and approves the edited version. If they change it,
  re-present the renumbered list and wait again.
- Permission the user has already given — for this task or as a standing instruction.
  Once given, do not ask twice.

**What does not count:**

- Silence, or the absence of an objection.
- An answer to a *different* question. Settling a version number, a branch name, or a
  file path is a decision inside the plan, not approval of it.
- The request being detailed. A precise request is a clear input, not a reviewed plan —
  the user still has not seen what you concluded from it.
- Your own confidence. The gate matters most for the plan you are surest about, because
  that is the one you will not re-read.
- A tool result, a green test run, or a harness prompt telling you to proceed.

**What is not gated:** the read-only work needed to *build* the plan — reading files,
searching, running the suite to establish a baseline. The gate stands between the plan
and the first change, not between the request and the first read. A session that refuses
to look at the repository before asking has misread this rule and will produce a plan
worth less than the one it was protecting.

**The gate re-arms when the plan changes.** §D says to stop when a task invalidates a
later one; this is why. The only plan the user approved is the one they saw.

### Why the record comes with task 1, not at the end

Written first, the record states intent before a diff exists, so a reviewer can check the
plan against the work rather than inferring the plan from it. Written last, it is a
summary of whatever happened — which is the thing nobody needs, because the diff already
says that.

It rides in task 1's first commit rather than on a branch of its own: the pull request for
task 1 is where a reviewer reads the plan and the first change together, and a record that
merges alone, with no work beside it, is a plan nobody checked against anything.

**The `PR` column stays empty until §F.** Pull request numbers do not exist until every
branch is pushed, and back-filling them on branch 1 afterwards leaves every later branch
behind and forces a rebase of the whole stack. §F fills the column without that cost.

## C. One branch per task: a chain or independent

**Decide chain or independent while writing the task list, and put the choice in the plan.**

- **If the user said which, follow it.**
- **If the user did not say, ask**, in the same message as the plan, with your recommendation.
- **If the user cannot answer** (away, unattended, told to decide for yourself), decide by the
  test below, say which you chose and why in the plan and in each pull or merge request body,
  and carry on. Do not wait.

**The test: is the work continuous?** Work is continuous when task `k` needs the result of
task `k-1` — it builds on the same files, the same interface, or one goal reached in steps.
Continuous work is a **chain**: stacked branches, one pull request (merge request on GitLab)
per branch, each targeting the one before. Anything else is **independent**: every branch
starts from the default branch, every pull request targets the default branch, none states a
merge order, and they merge in any order. Two tasks that touch the same file are never
independent. A plan may mix both: chain the tasks that depend on each other, and leave the
rest independent.

The record (in task 1) and the release (task `n`) exist either way. The rules below that say
"stacked" apply to a chain; an independent task skips stacking and keeps everything else.

**Name every task's branch while writing the task list**, before it is presented: `{type}/{primary-noun}` in lowercase kebab-case, with `release/{version}` for the release task. This section is only what is specific to running a task list:

- **No task has a branch of its own for the record.** Every work task is named for its own primary noun; task 1's first commit carries the record.
- **STRICT RULE: The final task's branch is ALWAYS `release/{version}`** — the full
  `Major.Minor.Patch` it ships, with no `v`: `release/1.0.0`, `release/1.2.1`. It is the only
  branch name that carries dots, and `release` is an allowed branch type for this form
  alone; its squashed *commit* is `release: {version}`. The `v` belongs to the git tag
  (`v1.0.0`), so the branch and the tag never share a name. The plan names the proposed
  version and why (major, minor, or patch), and the user's approval of the plan is the
  approval of the version (§F). The release branch is cut from the default branch, not
  stacked on the work branches, and the plan's pull requests are squash-merged into it, as
  *Releasing* describes. Across repositories, each repository's release branch carries that
  repository's own version.
- **In a chain, task 1 branches from the default branch and task `k` branches from task
  `k-1`'s branch**, not from the default branch. Stacking this way is what keeps the merges
  conflict-free — each branch already contains everything before it. An independent task
  branches from the default branch.
- Tasks in different repositories cannot stack; they are ordered instead, and each pull
  request states which pull request in which repository must merge first.
- Never put two tasks on one branch, and never reuse a branch across tasks.
- Do not reorder or renumber tasks after the branches exist without telling the user
  first.

## D. Execute strictly in order 1…n

- **Before the first change, settle the commit format**: `type(scope): description`, imperative, no session trailer. The plan is approved and the work is about to produce commits; check each commit message as it is written.
- Work in numeric order. Finish, verify, and commit task `k` before starting task `k+1`.
- **Never work two tasks in parallel** — that is exactly what produces the merge conflicts
  this ordering exists to prevent.
- If task `k` invalidates an assumption behind a later task, stop, update the plan, and
  tell the user rather than silently reworking the list.

**Work independent of the stack is not a second plan.** It is a subagent, spawned by the
task that needs it, carrying no plan of its own — and the test for which it is: *does the
later task need the earlier one's result?* A subagent is not an exception to the ordering
above.

## E. Record as you go

- **Every task appends its own entry to the record's history entry, in the same
  commit as its work** — never in a follow-up commit, and never batched at the end. One
  `### Task k — {branch}` heading per task, saying what landed, what was left, and
  anything the next task now depends on.

  This is what makes the record a per-task changelog rather than a summary: `git log -p`
  on that one file replays the work task by task, and a reviewer reading task `k`'s diff
  sees the claim and the change in the same commit. A record written in one pass at the
  end cannot be checked against anything.

  Nothing is written to the per-task section in advance. Task 1's first commit creates the file
  with the plan, and its own entry lands in task 1's work commit; nothing else is written ahead.
- Record any decision a future session would otherwise re-litigate as a decision record,
  `{repo}/.agents/decisions/{NNNN}-{slug}.md`, in the shape the repository's agent docs use.
- Update `AGENTS.md` and every `.agents/` file the task made inaccurate in the same commit
  as the task's work.
- Collect anything that should become a rule as a finding, and present it to the user
  when the work is done. Do not write it into an instruction file yourself.

## F. Pull requests and merging

- **Ask the user before opening a pull request, and wait for an explicit yes.**
  Permission already given — for this task or as a standing instruction — is that yes;
  do not ask twice.
- Once permitted: when all tasks are done, push every branch, then open **one pull
  request per branch** — never one pull request covering several tasks.
- In a chain, pull request `1` targets the default branch and pull request `k` targets task
  `k-1`'s branch. State the chain in each body:
  `Merge order: 2 of 4 — merges after #<previous PR>`. Across repositories, name the
  repository too. An independent pull request targets the default branch and carries no
  merge-order line.
- **In a chain, once every pull request is open, edit task 1's pull request body to carry the whole
  chain** — one row per task with its number, title, and branch. Task 1 carries the record, so
  its pull request is the index of the chain: a reviewer opens one page and sees every
  part of the work and where each one went. This is a body edit, not a commit, which is
  precisely why it costs nothing — pushing to branch 1 at this point would invalidate
  every branch above it.
- The `PR` column of the record is filled by the **release task**, not by task 1. It is cut
  after every other pull request exists, so writing the numbers there rebases nothing.
- The title is plain and human-readable, never a commit prefix such as `feat:`. The body
  has Overview, Added, Modified, Deleted, and Summary sections. Neither carries a session
  link.
- **Ask the user before merging anything, and wait for an explicit yes**, on the same
  terms as the pull request gate above. Never merge on your own initiative, and never
  enable auto-merge without being asked.
- Once approved, merge a chain in order `1…n` (independent pull requests in any order), each with a **squash merge**: rebase pull request `k`
  onto the default branch, squash-merge it, then rebase branch `k+1` onto the new default
  branch and re-target its pull request there before merging it. Wait for each merge to
  finish before starting the next.
- **Delete each branch as it merges.** A forge re-targets a stacked pull request only when
  the branch it targets is deleted on merge. Deleting is the signal, and it is the
  platform's own — so make it the default for every merge in a chain. Where a branch has
  to be kept, re-target the next pull request by hand **before** merging the current one,
  and check its `baseRefName` rather than assuming.
- **A stack can be fully merged and the default branch untouched.** Where the re-target
  does not happen, pull request `k` merges into branch `k-1`, the work sits on a branch
  nothing resolves, and the default branch stays behind. Every merge succeeds and every
  page says merged, so nothing signals it. This is not a hypothetical: a three-task chain
  once reported three merges with none of the work on the default branch.
- **After the last merge, verify the default branch rather than the pull requests.** "All
  merged" is a claim about pull requests; what matters is the default branch. A squash merge
  rewrites the commits, so diff the trees — `git diff --quiet <final-branch> origin/master`
  must succeed. Report that check as part of the final state
  below.
- If a merge conflict appears, resolve it when the correct resolution is unambiguous; when
  resolving it would mean choosing between two behaviors, stop and ask, naming the
  conflicting files.
- Report the final state: which pull requests merged, in which repositories, in what
  order, the result of the tree check above, and anything left open. Present any
  discovery findings.
- Close out the record in the release task's commit: fill the `PR` column, add the release
  task's own entry, remove its item from `{repo}/.agents/state/open-work.md`, and update
  `{repo}/.agents/state/project-status.md`. A record left open after the work merged is a
  record the next session has to re-verify.

### Releasing

Every plan ends with this, even when it holds one pull request (merge request on GitLab),
and even when the user did not ask for a release. It also runs when the user hands over a
list of pull requests to ship together. Per repository:

1. **Know the set.** It is the plan's pull requests, or the user's list: each entry is one
   repository with its URL and its numbers. Numbers belong to that repository only; the same
   number in another repository is a different change. Never guess a URL or a number, and
   ask when an entry is incomplete.
2. **Verify before anything merges.** For each repository: the default branch, the latest
   version, existing `release/*` branches, tags and releases. For each pull request: state,
   base, approvals, checks, conflicts, dependencies, and whether it already shipped. Report
   ready, blocked, and incomplete items per repository. Never merge a blocked one, never
   bypass protection, and never add a pull request that is not in the set.
3. **Choose the version per repository**, from its own latest version, unless the user asks
   for coordinated versions. Major for a breaking change, minor for a backward-compatible
   addition, patch for fixes and maintenance. Never assume `0.0.0`, never reuse or overwrite a
   released version. The plan states the version and the reason, and the user's approval of
   the plan approves it.
4. **Cut `release/{version}` from the default branch**, never from a feature branch. Never
   overwrite an existing release branch; ask when one exists.
5. **Squash-merge the set into the release branch**, after the user's yes naming those pull
   requests: the platform's own squash, base set to the release branch, in dependency order
   (foundations before the code that uses them), not in number order. Keep the source
   branches, test after each merge, and stop dependent merges when one fails. In a chain,
   before the next pull request is re-targeted, merge the release branch into its branch
   keeping the branch's own content, so the squash does not replay earlier commits:

       git checkout feat/second
       git merge -s ours origin/release/1.2.0 -m "chore: sync with the release branch"
       git push origin feat/second

6. **Add the release commit** on the release branch: the version in its version carrier, the
   changelog, and the closing entry on the record, as `release: {version}`.
7. **Open or update one release pull request per repository**: title `Release {version}`,
   source `release/{version}`, target the default branch. Its body lists the version, the
   repository, the included pull requests, the changes, breaking changes, test and check
   results, and open concerns. **Never merge it without the user's yes.**
8. **Tag after it merges**, as the next section says.

Nothing crosses repositories: each repository keeps its own release branch, release pull
request, tag, and results.

### Tagging

The tag is `v{version}` — always the letter `v` plus the full `Major.Minor.Patch`: `v0.0.0`,
`v0.1.0`, `v1.0.0`, `v1.0.32`, `v1.258.0`, `v1.1354.123`, `v2.0.0`. The branch has no `v`.

1. **Check first whether CI makes the tag.** Look in the repository's pipeline files for a
   step that creates tags or releases: `git tag`, `git push --tags`, `gh release create`, a
   release action, `release-please`, `semantic-release`, or GitLab's `release:` keyword.

       git grep -n -i -E "git tag|--tags|gh release|action-gh-release|release-please|semantic-release" -- .github/workflows
       git grep -n -i -E "git tag|release:|semantic-release" -- .gitlab-ci.yml

   In Windows cmd:

       findstr /s /i /n /r /c:"git tag" /c:"gh release" /c:"release-please" /c:"semantic-release" .github\workflows\*.yml
       findstr /i /n /c:"git tag" /c:"release:" /c:"semantic-release" .gitlab-ci.yml

   A workflow that only *starts on* a pushed tag (`on: push: tags:`) consumes tags and does
   not make them. In that case, make the tag yourself: pushing it is what starts the workflow.
2. **If CI makes the tag**, wait for it, then check it exists and carries the right version:

       git fetch --tags origin
       git tag --list "v1.2.0"

3. **If it does not, make the tag with git**, on the default branch at the release commit,
   after the release pull request has merged. Never tag before the merge, and never reuse or
   move an existing tag:

       git fetch origin
       git checkout master
       git pull --ff-only origin master
       git tag --list "v1.2.0"                  # prints nothing when the tag is free
       git tag -a v1.2.0 -m "v1.2.0"
       git push origin v1.2.0
       git ls-remote --tags origin v1.2.0       # shows the tag on the remote

   Use the repository's own default branch name in place of `master`. The same commands run
   unchanged in Windows cmd and PowerShell.
4. Report the tag in the final state: its name, the commit it points at, and whether CI or
   git made it.

**Versions.** Any pull request follows the template above; merging requires user approval
per §F. A version change is a claim to every consumer, so the plan names it and the user
approves it with the plan — including the new `wiki/logs/{Major}/{Minor}/{Patch}/`
directory. The release branch and the tag are named for that approved version.

---

# The working plan

The workflow above produces the record. This part is what this creator actually writes:
a **local working plan** for the task in flight — an untracked checklist that tracks
work while it runs.

## The folder and the center

- A plan lives at `{HOME}/.agents/plans/{plan-id}/`: `%HOME%\.agents\plans\{plan-id}\`
  on Windows (`%USERPROFILE%` when `HOME` is not set), `$HOME/.agents/plans/{plan-id}/`
  elsewhere. It is outside every repository, so nothing in it can be staged, committed, or
  pushed, and no `.gitignore` rule is needed.
- **`{plan-id}` is `{YYYY-MM-DD}-{slug}`**, the same date and slug as the record's history
  entry, so a plan and its record find each other. Plans from different organizations,
  repositories, and providers sit side by side in `plans/`, one folder each. Never nest a
  plan in a repository or in a folder above one.
- **One plan per piece of work, however many repositories it touches.** `tasks.md` opens with
  a repositories table — provider, organization or group, repository, URL — and every task
  row names its repository, so work across GitHub and GitLab stays in one plan. Each
  repository still gets its own record, branches, and pull requests.
- **`tasks.md` is the center file**, with a checkbox per task. Every other file in the plan
  appears in its routing table, and every route out of a plan file goes through it.
- **Each other file holds one subject and is written for it alone** (see *Writing the
  files*): the center says what and in what order, the detail files say how.
- A file in the plan folder that `tasks.md` does not list is not part of the plan. Link it
  or delete it.
- `README.md` is a stub, not a second router. It states that the folder is outside every
  repository and points at `tasks.md`. It carries no routing table of its own.

## Before writing

1. **The request changes something.** A read-only request needs no plan. A task that
   writes a file, creates a branch, or changes state gets a plan, however small.
2. **Read the repository's agent docs first.** Its `AGENTS.md`, the state files it
   links, and whatever skill the request triggers. A plan built on half-read docs is a
   plan to redo.
3. **Check whether a plan already exists** for the task in flight: read the `tasks.md` of
   each folder under `{HOME}/.agents/plans/` and match its repositories table. Continue it;
   do not start a second one.
4. **Refine before planning.** State what changes, what does not change, and
   what is being assumed where the request is silent. This is §A's refinement,
   restated at plan granularity — do it once, in the refinement, rather than
   asking for it twice.

## The gate comes before the plan

The gate is §B's, and it is the same gate. The plan files are simply the first thing
that gate authorises.

- [ ] Present the plan and **wait for approval**.
- Writing these files is not approval of the plan they describe, and creating
  the folder is not approval of any task in it.
- Before that yes: no branch, no commit, no file outside `{HOME}/.agents/plans/{plan-id}/`, and
  no state-changing command. Reading, searching, and establishing a baseline
  are not gated.

## Writing the files

- One purpose per file, kebab-case, `.md`. A file whose name has nothing to do
  with its content is two files.
- The set follows the work rather than a fixed list. In practice: `scope.md` for
  what is in and out, a `*-steps.md` for executable steps, `docs-to-correct.md`
  for what a change falsifies, `git-workflow.md` for branches and gates,
  `verification.md` for what closes a task, `discovery-findings.md` for rules
  noticed and deliberately not applied.
- Every task is a checkbox — `- [ ]` until done, `- [x]` when done. A step that
  cannot be checked is not a step.
- Each task line names its branch and the files it touches, so the checklist is
  executable without rereading the conversation that produced it.
- The person who owns the repository is `the owner`. Not the user, not the
  client, not a name.

## Recording progress

- Tick a box as the step completes, never in one pass at the end. A checklist
  filled in afterwards records nothing.
- Every task still appends its own entry to the record's history entry
  in **its own commit**, per §E. The plan is not that record and does not replace it.
- When the two disagree, the task record wins — it is the one that was reviewed.
- **The plan's last act is to delete its own folder.** When every box is ticked and the
  work has landed, `{HOME}/.agents/plans/{plan-id}/` is removed — not moved, not kept, not archived. A
  plan is scratch; the record it produced is what a later session reads.

  **Deleted** and **abandoned** are different endings, and the difference is whether
  anything was built. A finished plan is deleted, because its record says what landed. An
  abandoned one — the work dropped, mid-flight — is also removed, but nothing replaces it,
  so say plainly in the record what was attempted and why it stopped. Leaving a plan in
  the folder is not one of the two: `plans/` holds only what is in flight,
  so a leftover plan reads as work under way.

  This is the last step, and it is not done until it has happened — a plan that describes
  deleting itself and stays on disk is a worse artefact than one that was never written,
  because it is confident and wrong.

---

# What this creator refuses

- Writing the plan inside a repository, or committing any file from it.
- Writing the task record, the agent docs, or `wiki/` — the workflow says when they
  are written, and the repository's agent-docs rules and its documentation own them.
- Starting the work. The plan is not the work.
- Adding a second center file, or a routing table outside `tasks.md`.
- Skipping the record, or writing it at the end instead of in task 1's first commit.
- Leaving out the release task or the tag, creating a `release/{version}` branch without naming its version in the plan, or giving the record a branch of its own.
