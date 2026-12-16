# 6.0.14

**Released 2026-12-16.** The GitLab runner skill keeps the runner token off the command line.

## Changed

- `gitlab-self-runner-install`: register without `--token`, though GitLab's "Register runner"
  page offers a command with it, so the token stays out of shell history and the process
  list; the UI shows the token only briefly and it then lives only in `config.toml`; a saved
  copy of that page counts as an exposed token; `gitlab-runner run` to watch the first jobs.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`)
and start a new session.
