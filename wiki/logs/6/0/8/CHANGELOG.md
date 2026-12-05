# 6.0.8

**Released 2026-12-05.** The plugin is now always on: a SessionStart hook loads its rules into
every session, so its skills apply without being invoked, the same way `lxagents-memory` works.

## Added

- `hooks/hooks.json` and `hooks/session-start.md`.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`) and start a new session.
