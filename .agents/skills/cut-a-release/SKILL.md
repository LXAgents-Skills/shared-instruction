---
name: cut-a-release
description: Ships a new plugin version as the last task of a chain. Use it when a chain of work is ready to release.
metadata:
  tags: agents/skill area/release
  updated: "2026-12-05"
---

# Cut a Release

Publishes a new version of the `lxagents-shared-instruction` plugin on a `release/{version}` branch.

## When to Use

- The last task of a chain of work, after every other task's branch is ready.

## Prerequisites

- The owner approved the version. A release is a patch bump unless the owner asks for more.

## Steps

1. Branch `release/{version}` from the previous task's branch.
2. Set `version` in `.claude-plugin/plugin.json`.
3. Add `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` with the release date, the changes, and a **Consumers must** line.
4. Close the task record: fill its PR column, add the release task's entry, remove the item from [[open-work]], and update [[project-status]].
5. Run [Validate the Plugin](../validate-plugin/SKILL.md).

## Verification

- `./scripts/validate.sh` and `claude plugin validate .` pass.
- After the merges, the release branch's content is on `master`. Do not create a git tag without the owner's approval.
