---
name: cut-a-release
description: Ships a new plugin version as the last task of a plan, from the PRs the owner names, and tags it. Use it for the release task of every plan.
metadata:
  tags: agents/skill area/release
  updated: "2026-12-05"
---

# Cut a Release

Publishes a new version of the `lxagents-shared-instruction` plugin on a `release/{version}` branch.

## When to Use

- Every plan ends with this task, even for one pull request. The owner names the PRs to merge.

## Prerequisites

- The plan named the version and the owner approved the plan. A release is a patch bump unless the owner asks for more.
- Each named pull request is open and verified.

## Steps

1. Branch `release/{version}` from the default branch, and squash-merge the named pull requests into it.
2. Set `version` in `.claude-plugin/plugin.json`.
3. Add `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` with the release date, the changes, and a **Consumers must** line.
4. Add the release's entry to the task record, and update [[project-status]].
5. Run [Validate the Plugin](../validate-plugin/SKILL.md).

## Verification

- `./scripts/validate.sh` and `claude plugin validate .` pass.
- After the merges, the release branch's content is on `master`. After the release PR merges, with the owner's yes, tag `v{version}`: check CI first, else `git tag -a v{version} -m "v{version}"` and `git push origin v{version}`.
