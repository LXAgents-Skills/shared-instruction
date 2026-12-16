# 6.0.15

**Released 2026-12-16.** A release commit is now `release: {version}`, and squash merges get a commit-format message.

## Changed

- `commit-conventions`: `release` is a commit type for the release commit alone:
  `release: 1.2.0`, or `release: 1.2.0 (#42)` after a squash merge. It replaces
  `chore(release): …`. A repository whose commit linter checks types adds `release` to it.
- `branching-strategy`, `plan-creator`: the squashed commit of a `release/{version}` branch is
  `release: {version}`.
- `github-pull-requests`: set the squash subject with `--subject`, in the commit format.
- `gitlab-merge-requests`: set the squash message with `--squash-message`, in the commit format.

## Fixed

- `gitlab-merge-requests`: named glab flags that do not exist (`--squash-commit-message`,
  `--squash-commit-description`, `--merge`, `--when-pipeline-succeeds`); it now names
  `--squash-message` and `--auto-merge`, and says `--remove-source-branch` deletes only the
  branch on the server.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`)
and start a new session. Write the next release commit as `release: {version}`; a CI rule or
script that matches `chore(release)` must match `release: ` too.
