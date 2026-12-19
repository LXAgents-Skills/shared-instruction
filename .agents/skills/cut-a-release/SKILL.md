---
name: cut-a-release
description: Ships a new plugin version from the PRs the owner names. Use it only when the owner asks for a release.
metadata:
  tags: agents/skill area/release
  updated: "2026-12-05"
---

# Cut a Release

Publishes a new version of the `lxagents-shared-instruction` plugin on a `release/{version}` branch.

## When to Use

- The owner asks for a release and names the pull requests to include. Never start one unasked.

## Prerequisites

- The owner approved the version. A release is a patch bump unless the owner asks for more.
- Each named pull request is open and verified.

## Steps

1. Branch `release/{version}` from the default branch, and squash-merge the named pull requests into it.
2. Set `version` in `.claude-plugin/plugin.json`.
3. Add `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` with the release date, the changes, and a **Consumers must** line.
4. Add the release's entry to the task record, and update [[project-status]].
5. Run [Validate the Plugin](../validate-plugin/SKILL.md).

## Verification

- `./scripts/validate.sh` and `claude plugin validate .` pass.
- After the merges, the release branch's content is on `master`. Do not create a git tag without the owner's approval.
