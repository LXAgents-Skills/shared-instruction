# 6.0.17

**Released 2026-12-20.** A pull request body no longer carries an empty section.

## Changed

- `pull-request-template`: Overview and Summary are always written. Added, Modified and Deleted are left out, heading included, when they have nothing. The description changes to match.
- `branch-and-commit`: the body line says the same.
- `auto`: carries the new `pull-request-template` description.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`) and start a new session. Write no "None" section in a pull request body.
