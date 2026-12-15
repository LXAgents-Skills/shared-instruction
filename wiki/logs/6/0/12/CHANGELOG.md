# 6.0.12

**Released 2026-12-16.** A new skill sets up a self-managed GitLab runner, so a group without
shared-runner compute minutes can still run its pipelines.

## Added

- `gitlab-self-runner-install`: read the job's failure reason first, create the runner and
  keep its `glrt-` token out of chats and logs, write `config.toml` with the docker executor
  and its `[runners.docker]` section, turn off shared runners for the project, check the
  runner's settings, and fix the failures in the order they appear.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`)
and start a new session.
