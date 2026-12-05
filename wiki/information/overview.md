# Overview

`LXAgents-Skills/shared-instruction` holds the conventions that every LXAgents repository
follows: how to plan a multi-step request, name a branch, write a commit, open a pull
request, cut a release, lay out directories, review and optimize code, and work with the
GitHub and GitLab APIs.

## Why a plugin

The set used to be served by a Rust MCP server, one tool per markdown file, with a hub tool
that every session had to call first to learn which other tool applied. It now ships as
Agent Skills in the Claude Code plugin `lxagents-shared-instruction`:

- **No server to run.** Installing the plugin is the whole setup. There is nothing to build,
  no port, and no token.
- **The description is the trigger.** Each skill's `description` says what it is and when to
  use it, so the client loads a skill only when a task needs it. The hub is gone; its
  trigger conditions now live in the descriptions.
- **One copy.** Repositories install the plugin rather than copying the conventions, so a
  fix reaches every repository at its next update.

## What changes reach consumers

A change under `skills/` changes the behaviour of every repository that installs the plugin.
That is why each change ships as a versioned release with a changelog in `wiki/logs/`, and
why the changelog says what consumers must do.
