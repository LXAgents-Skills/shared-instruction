# 6.0.13

**Released 2026-12-16.** The GitLab runner skill now covers installing the runner itself,
from GitLab's official package repositories.

## Changed

- `gitlab-self-runner-install`: new section 2a installs `gitlab-runner` on deb and rpm
  systems (read the repository script before running it, keep the runner on the GitLab
  instance's major and minor version, pin `gitlab-runner-helper-images` with a pinned
  runner, `NO_DOCKER_PRUNE=1` to keep other containers, take the signing key from GitLab's
  page). Two failures added: the apt helper-images dependency error and `No such file or
  directory` from dotfiles in the `gitlab-runner` home.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`)
and start a new session.
