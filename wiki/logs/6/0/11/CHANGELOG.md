# 6.0.11

**Released 2026-12-14.** A UserPromptSubmit hook now repeats the always-run skill order before
every user message, not only at session start.

## Added

- `hooks/every-prompt.md`, printed by a new UserPromptSubmit entry in `hooks/hooks.json`: read
  `plan-creator`, then `branching-strategy` while writing the task list, then
  `commit-conventions` after the plan is approved, and keep `discovery-protocol` active.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`)
and start a new session.
