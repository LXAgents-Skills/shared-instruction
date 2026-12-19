# 6.0.16

**Released 2026-12-20.** Every plan ends with a release task and a tag, and the plan and release rules for chains, the working plan folder, and the `auto` index are now in the plugin.

## Changed

- `plan-creator`, `branching-strategy`, `branch-and-commit`, `shared-instructions`: the last task of every plan is `release/{version}`, even for one pull request. The plan names the proposed version, and approving the plan approves it. The plan has no `plan/` branch and lives at `{HOME}/.agents/plans/{plan-id}/`.
- `github-pull-requests`, `gitlab-merge-requests`, `git-hosting-common`, `github-releases`: after the release request merges, tag `v{version}`. Check CI for an existing tag first; otherwise make it with `git tag -a`, with bash and Windows cmd.exe examples.
- `versioning`, `changelog-creator`: the plan carries the version proposal; the tag carries a `v`, the branch and the log directory do not.
- Plans choose chain or independent pull requests: follow the user, else ask, else a chain only for continuous work.

## Added

- `skills/auto/SKILL.md`, an index of every skill (title, id, description, trigger, untrigger) printed at session start. Skills no longer name other skills.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`) and start a new session. Plans now end with a release task, and a release is tagged `v{version}`.
