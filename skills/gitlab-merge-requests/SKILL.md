---
name: gitlab-merge-requests
description: Creating, reviewing, and merging GitLab merge requests — draft state, pipelines, approvals, and the iid-versus-id distinction that produces wrong answers. Use this skill whenever you create, review or merge a GitLab merge request.
---

# GitLab merge requests

A GitLab merge request is a GitHub pull request under a different name. This page covers
only what differs.

## iid, not id

**The single most important difference on this page.**

| | GitHub | GitLab |
|---|---|---|
| UI / URL number | `id` == the number shown | **`iid`** (per-project) |
| Global internal id | — | `id` (increments across all of GitLab) |

    glab mr view 42                     # 42 = the IID — correct
    glab api projects/owen%2Fapp/merge_requests/42    # IID — correct
    glab api projects/12345/merge_requests/42         # also IID — correct

The **path** takes the numeric project id or the URL-encoded path; the **last segment** takes
the IID. Fetching a merge request by global `id` gives a plausible-looking object from a
*different project*, which is why this bug survives review — nothing errors.

## Creating

    glab mr create --source-branch feature --target-branch main --title "…" --description "…"
    glab mr create --draft

`--description` takes a string; for anything long, write a file and use
`--description-file`. Interactive prompting fails without a TTY, so pass everything.

**Drafts are prefixed with `Draft:` in the title by convention, and the flag is separate.**
Older API versions use `WIP:`. Either way, a draft **cannot be approved or merged** while it
is a draft — so a draft MR under an approval rule waits for a person, and no amount of
pushing unblocks it.

Related flags: `--assignee`, `--reviewer`, `--label`, `--milestone`, `--remove-source-branch`
(delete on merge), `--squash-before-merge`.

### Chain or independent

`--target-branch` decides which. **Independent** merge requests target the default branch. A
**chain** (continuous work, each task building on the last) targets the previous task's
branch, so each merge request shows only its own change. If the user did not say which and
cannot be asked, continuous work is a chain and anything else is independent; say which you
chose in the description.

    glab mr create --source-branch feat/pr-mr-skills --target-branch feat/chain-rules --title "…" --description-file mr.md

Merge bottom-up with `--remove-source-branch`: GitLab re-targets the merge request that
targeted the deleted branch. Read `target_branch` before each merge, and re-target by hand
if it did not move:

    glab mr update {iid} --target-branch main

Rebase the next branch onto the new default branch after a squash merge, and check that the
default branch holds the final tree afterwards.

## Reading

    glab mr view {iid}
    glab mr list --state opened --assignee "@me"
    glab mr diff {iid}
    glab api projects/{id}/merge_requests/{iid} --jq '{state,merge_status,detailed_merge_status}'

**States:** `opened`, `merged`, `closed`, `locked`.

**`merge_status`** is `can_be_merged`, `cannot_be_merged`, `checking`, `unchecked` — and
`checking` is transient while GitLab computes it. **`unchecked` means not yet computed**, and
reading it as `cannot_be_merged` produces a false conflict.

**`detailed_merge_status`** is the informative one and has more states than `merge_status`:
`mergeable`, `broken_status`, `ci_must_pass`, `ci_still_running`, `discussions_not_resolved`,
`draft_status`, `not_approved`, `blocked_status`, `unchecked`. `merge_status` collapses these
into a yes/no and loses the reason. **Read this field, not `merge_status`.**

## Pipelines

An MR shows the pipeline status of its **head** commit. A pipeline that passed on the target
branch says nothing about this MR.

`glab mr merge --auto-merge` (the API's `merge_when_pipeline_succeeds`) merges
automatically once the pipeline goes green and approvals are in. Unlike GitHub's `--auto`,
this one genuinely waits: the merge does not happen immediately if checks already passed and
approvals are outstanding. State the distinction when proposing it.

## Approvals

GitLab's approval rules are **project-configured**, not universal:

    glab api projects/{id}/merge_requests/{iid}/approvals

Returns `approved` (bool), `approvals_required`, `approvals_left`, and `approved_by`. The
rule can depend on the author (no self-approval), the target branch, and file paths — so
"one approval" is not always one approval.

**Approval can be reset** when new commits land, if the project requires it. An MR approved
at 14:00 may need re-approval after a push at 14:05.

**Drafts cannot be approved.** Same trap as GitHub's.

## Merging

    glab mr merge {iid} --squash --remove-source-branch --squash-message "…"
    glab mr merge {iid}
    glab mr merge {iid} --rebase

Same three methods as GitHub with the same meanings; without `--squash` or `--rebase` the
project's merge method applies. `--squash` collapses the work into one commit and **discards
the individual commits' messages**; `--squash-message` sets the message of that one commit
(the API's `squash_commit_message`). `--remove-source-branch` deletes the source branch on
the server; a local copy stays.

Write the squash message as a Conventional Commit with the MR number:

    glab mr merge {iid} --squash --remove-source-branch --squash-message "feat(auth): add token refresh (!{iid})"
    glab mr merge {iid} --squash --remove-source-branch --squash-message "release: 1.2.0 (!{iid})"

An MR's title is never a commit subject (an MR title is plain and human-readable), so the
default message is the wrong one.

**Merge is not instant.** GitLab's merge is asynchronous — the request is accepted and the
merge happens shortly after. A `200` means accepted, not merged. Poll
`state == "merged"` before reporting success.

## Release merge request

To ship a user-selected list of merge requests together, cut `release/{version}` from the
default branch, re-target each selected merge request onto it, and squash-merge each one,
**without** `--remove-source-branch` (the source branches stay for traceability):

    glab mr update {iid} --target-branch release/1.2.0
    glab mr merge {iid} --squash --squash-message "feat(auth): add token refresh (!{iid})"

Merge in dependency order, not number order, and only the merge requests the user listed.
Then open or update one merge request, never two for the same version:

    glab mr create --source-branch release/1.2.0 --target-branch main --title "Release 1.2.0" --description-file release.md

Do not merge it without the user's yes. After it merges, tag the merge commit `v{version}`
(the branch has no `v`). First check whether CI already makes the tag:

    git grep -n -i -E "git tag|--tags|release-cli|release-please|semantic-release" -- .gitlab-ci.yml
    git fetch --tags origin && git tag --list "v1.2.0"

Windows cmd.exe: `findstr /i /r "git.tag release-cli release-please semantic-release" .gitlab-ci.yml`.
If a tag is listed, CI made it: report it. If not, make it by hand on the updated default branch:

    git fetch origin
    git checkout main
    git pull --ff-only origin main
    git tag -a v1.2.0 -m "v1.2.0"
    git push origin v1.2.0
    git ls-remote --tags origin v1.2.0

Never tag before the merge, never move or reuse a tag, and report its name, commit, and
whether CI or git made it. An `iid` belongs to one project, so pass
`--repo {group}/{project}` on every call when working in more than one.

## Squash and commit-message defaults

GitLab composes the squashed message from the project's squash commit template, by default
the MR title, unless `--squash-message` is given. **Check the setting before relying on it**:
the resulting history differs between projects with no explicit configuration.

## Agents

**Say what a merge costs before doing one.** A merged MR is closed to further commits and
`--remove-source-branch` is not undoable through the forge. Propose, do not assume.

**Check `detailed_merge_status` for the reason** before reporting a block — it names whether
it is drafts, approvals, discussions, or CI, and guessing sends you down the wrong path.

**Never approve your own MR.** Several projects forbid it outright and the API rejects it.

**Never merge without being asked.** An agent that opens and merges in the same turn has
removed the only review.

**"Pipeline passed" ≠ "mergeable"** — same as GitHub, plus `not_approved` and
`discussions_not_resolved` are normal waiting states, not failures.

**Windows (cmd.exe):** there is no single-quote quoting, so quote with double quotes and
write a long description to a file. Continue a line with `^`, and use `%TEMP%\mr.md` for the
file. PowerShell continues with a backtick. In a `.bat` file a literal `%` is `%%`.

**Sandbox:** needs the network; 403 in-session.
