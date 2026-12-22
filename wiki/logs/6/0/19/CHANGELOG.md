# 6.0.19

**Released 2026-12-22.** The release commit is `release: {version}` again; only the pull or merge request title is `Release {version}`.

## Changed

- `commit-conventions`: `release` is a commit type again, `release: 1.2.0` or `release: 1.2.0 (#42)` after a squash merge. The text says the request carrying the release is titled `Release 1.2.0`, so set the squash subject by hand instead of accepting the title.
- `branching-strategy`, `plan-creator`, `github-pull-requests`, `gitlab-merge-requests`: the squash subject and the release commit read `release: {version}`.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`) and start a new session. Title the release pull or merge request `Release {version}`, and squash it with the subject `release: {version}`.
