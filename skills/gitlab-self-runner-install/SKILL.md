---
name: gitlab-self-runner-install
description: Install, register and run a self-managed GitLab runner with the docker executor on a Linux machine or a Codespace, so pipelines run without shared-runner compute minutes - token handling, config.toml, project settings, and the failures in the order they appear. Use this skill whenever a GitLab pipeline fails with ci_quota_exceeded or out of compute minutes, or when you set up, register, configure or debug a self-hosted GitLab runner.
---

# GitLab Self-Managed Runner Install

A self-managed runner runs a project's jobs on a machine you control, so the jobs cost no
shared-runner compute minutes. This page sets one up with the **docker** executor and lists
the failures in the order they show up.

Every step that changes a runner, a project setting or a group setting is outward: ask the
user first, unless they have already asked for it.

## 1. Read the failure first

Do not install anything before reading why the jobs failed:

```bash
glab api "projects/{group}%2F{project}/pipelines/{pipeline_id}/jobs" \
  | python3 -c "import sys,json;[print(j['name'],j['status'],j.get('failure_reason'),(j.get('runner') or {}).get('description')) for j in json.load(sys.stdin)]"
```

| `failure_reason` | Runner description | Means |
|---|---|---|
| `ci_quota_exceeded` | `*.saas-linux-*.runners-manager.gitlab.com` | A shared runner took the job and the namespace has no minutes left. A self-managed runner fixes it. |
| `script_failure` | your runner | Your runner ran the job; read the job log (section 6). |
| `runner_system_failure` | your runner | The runner could not prepare the job: usually its executor configuration (section 6). |

## 2. The machine

- Linux with Docker working for the user that runs the runner: `docker info >/dev/null && echo docker ok`.
- `gitlab-runner` installed (next section). GitLab publishes packages for current Debian,
  Ubuntu, Mint, Raspbian, RHEL, Fedora, Oracle Linux, Amazon Linux, openSUSE and SLES
  releases; on other distributions use the binary download or a deb or rpm from GitLab's
  download bucket.
- A Codespace works, with two limits: it stops after its idle timeout (30 minutes by default),
  and the runner stops with it; and it is only as available as the browser tab or the
  timeout keeps it. Keep it open while pipelines run, or raise the idle timeout.

## 2a. Install gitlab-runner

Installing a package is a change on the user's machine: ask first. Add GitLab's package
repository, reading its setup script before it runs as root:

```bash
# Debian, Ubuntu, Mint
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" -o script.deb.sh
less script.deb.sh
sudo bash script.deb.sh
sudo apt install gitlab-runner

# RHEL, Fedora, Amazon Linux
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh" -o script.rpm.sh
less script.rpm.sh
sudo bash script.rpm.sh
sudo dnf install gitlab-runner      # or: sudo yum install gitlab-runner
```

- **Keep the runner on the same major and minor version as the GitLab instance**, with the
  latest patch. GitLab.com always runs the newest release, so the latest package fits it.
- **A pinned version on deb needs its helper images at the same version**, or apt stops with
  `gitlab-runner : Depends: gitlab-runner-helper-images (= X) but Y is to be installed`:

  ```bash
  apt-cache madison gitlab-runner
  sudo apt install gitlab-runner=17.7.1-1 gitlab-runner-helper-images=17.7.1-1
  ```

  On rpm: `yum list gitlab-runner --showduplicates | sort -r`, then
  `sudo yum install gitlab-runner-{version}`.
- **Installing or upgrading prunes unused Docker images and containers** on the machine. On a
  machine that also runs other containers, prefix the install with `NO_DOCKER_PRUNE=1`.
- Upgrade with the same package manager (`sudo apt update && sudo apt install gitlab-runner`).
- The package creates a `gitlab-runner` user whose home has no shell dotfiles. Keep it that
  way: a `.bashrc` or `.profile` there can break jobs (section 6).
- For a signature check of a downloaded package, take the current signing key from GitLab's
  runner installation page, not from a copy: GitLab rotates it, and an expired or revoked key
  proves nothing.

## 3. Create the runner and handle its token

Create the runner in the GitLab UI at the level that should share it: a **group** runner
(Group > Build > Runners > New group runner) serves every project in the group; a project
runner serves one.

- Tick **Run untagged jobs** unless every job in the project has `tags:`. A runner without
  it never receives an untagged job, and nothing reports why.
- The UI shows a runner authentication token starting `glrt-`. It is a secret: whoever holds
  it can register a runner as this one and receive the project's jobs, including their CI
  variables.
- **The user types the token into the machine; it never passes through a chat, a log, a
  commit, or a command line you run.** If the token is pasted into a conversation, tell the
  user to reset it (runner edit page > reset token, or
  `POST /runners/{id}/reset_authentication_token`) and put the new one in `config.toml`.

Register on the machine, which the user runs:

```bash
gitlab-runner register --url https://gitlab.com --executor docker --docker-image alpine:3
```

It prompts for the token and writes `config.toml`: `~/.gitlab-runner/config.toml` when run
as a normal user, `/etc/gitlab-runner/config.toml` under `sudo`.

- **Leave `--token` out.** The page GitLab shows after creating a runner offers a ready
  command, `gitlab-runner register --url https://gitlab.com --token glrt-...`. With the token
  on the command line it lands in the shell history and in the process list of everyone on
  the machine. Run the command above and type the token at the prompt instead.
- **The UI shows the token for a short time only.** After registering, it exists only in
  `config.toml`; the UI cannot show it again. A lost token means resetting it, not looking it
  up.
- A copy of that page (a saved file, a screenshot, a pasted transcript) holds the token too:
  treat it as exposed, reset the token, and delete the copy.
- After registering, `gitlab-runner run` in the foreground shows the runner pick up jobs; a
  runner installed as a service does not need it.

## 4. config.toml

The `[[runners]]` block needs a `[runners.docker]` section. An `executor = "docker"` line
without it fails every job with `missing docker configuration`.

```toml
concurrent = 1
check_interval = 0

[[runners]]
  name = "my-runner"
  url = "https://gitlab.com"
  id = 0                       # written by register
  token = "glrt-..."           # written by register; never shown to anyone
  executor = "docker"
  [runners.cache]
    MaxUploadedArchiveSize = 0
  [runners.docker]
    image = "alpine:3"         # default when a job has no image:
    privileged = false
    volumes = ["/cache"]
    pull_policy = ["if-not-present"]
    shm_size = 0
```

- `concurrent` caps jobs run at once on this machine. With `1`, a pipeline's jobs queue
  behind each other.
- `privileged = true` is needed only for docker-in-docker jobs. It gives the job root on the
  host; leave it off unless a job needs it.

Start it in the foreground (`gitlab-runner run`) to watch it, or install it as a service
(`sudo gitlab-runner install && sudo gitlab-runner start`) on a machine that stays up.

## 5. Point the project at it

With shared runners still enabled, GitLab keeps giving jobs to them, and they keep failing on
quota. Turn them off for the project, with the user's yes:

```bash
glab api --method PUT "projects/{group}%2F{project}" -f shared_runners_enabled=false
```

Check the runner the jobs will reach:

```bash
glab api "runners/{runner_id}" \
  | python3 -c "import sys,json;j=json.load(sys.stdin);print({k:j.get(k) for k in ['status','paused','run_untagged','locked','access_level','maximum_timeout','tag_list']})"
```

Want `status: online`, `paused: false`, `run_untagged: true` (or tags matching the jobs), and
`access_level: not_protected` unless only protected branches should run. Raise
`maximum_timeout` (seconds) when a first, uncached build runs longer than it.

Then start a fresh pipeline; re-running an old job keeps the old runner choice:

```bash
glab api --method POST "projects/{group}%2F{project}/merge_requests/{iid}/pipelines"
```

## 6. Failures, in the order they appear

| Symptom | Cause | Fix |
|---|---|---|
| Jobs fail `ci_quota_exceeded` on a `gitlab.com` runner | Shared runners still enabled | Section 5. |
| Jobs stay `pending`, runner online | Run untagged off, tags mismatch, or runner paused or locked to another project | Section 5 check. |
| Log: `Using Shell (bash) executor`, then `command not found` or `apt-get` permission denied | `shell` executor: `image:` is ignored and scripts run on the host as the runner's user | Set `executor = "docker"` and add `[runners.docker]` (section 4). |
| `Preparation failed: missing docker configuration` | `executor = "docker"` with no `[runners.docker]` | Section 4. |
| `permission denied ... /var/run/docker.sock` | Runner's user cannot use Docker | Add the user to the `docker` group, or run under `sudo` with `/etc/gitlab-runner/config.toml`. |
| `Checking for jobs... failed ... connection reset by peer` | Network blip to gitlab.com | Harmless once. If every poll fails, check the machine reaches `https://gitlab.com`. |
| Job ends `job timeout` | `maximum_timeout` or the project's timeout too short | Raise the runner's `maximum_timeout` or the project's CI timeout. |
| Runner gone after a while | The Codespace stopped on idle | Section 2. |
| apt: `Depends: gitlab-runner-helper-images (= X) but Y is to be installed` | A pinned runner version without the same helper-images version | Install both at one version (section 2a). |
| Shell-executor jobs fail `No such file or directory` before the script | Dotfiles in the `gitlab-runner` user's home (`.bashrc`, `.profile`, `.bash_logout`) | Remove them: `sudo rm /home/gitlab-runner/.profile /home/gitlab-runner/.bashrc /home/gitlab-runner/.bash_logout`. |

## Why docker and not shell

The `shell` executor runs every job's script directly on the machine as the runner's user.
It ignores `image:`, so jobs written for a container (installing packages as root, calling
tools the image provides) fail. Worse, merge request code then runs with whatever the
machine holds: its environment variables, including a Codespace's `GITHUB_TOKEN`, its files,
and its git credentials. The docker executor gives each job a fresh container without them.
Choose `shell` only for a machine dedicated to CI that holds no credentials, and only for a
project whose merge requests come from people you trust.
