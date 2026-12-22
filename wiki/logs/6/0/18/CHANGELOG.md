# 6.0.18

**Released 2026-12-22.** The release commit subject is `Release {version}`.

## Changed

- `commit-conventions`: `release` is no longer a commit type. The commit of a `release/{version}` branch is `Release {version}`, such as `Release 1.2.0 (#42)` after a squash merge, the one subject that is not a Conventional Commit.
- `branching-strategy`, `plan-creator`, `github-pull-requests`, `gitlab-merge-requests`: the squash subject and the examples read `Release {version}`.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`) and start a new session. Write the next release commit as `Release {version}`; a commit linter that allowed `release: ` must allow subjects that start with `Release `.
