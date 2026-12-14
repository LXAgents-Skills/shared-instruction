# 6.0.9

**Released 2026-12-14.** `plan-creator`, `branching-strategy`, and `commit-conventions` now run
on every task in a fixed order, `discovery-protocol` is active on every task, and a repository's own procedures become real
skill folders.

## Added

- `repository-skills`: a repository's own procedures live at
  `.agents/skills/{skill-name}/SKILL.md`, one procedure per folder, only for procedures that
  cannot run in another repository, and are read only when named.

## Changed

- `plan-creator` applies to every task that changes anything, reads `branching-strategy`
  while writing the task list, and reads `commit-conventions` once the plan is approved,
  before the first change. It no longer restates branch or commit formats.
- `branching-strategy` fires during planning and lists `plan` as an allowed type for task 1.
- `commit-conventions` fires once the plan is approved, before the work starts.
- `discovery-protocol` fires on every task from the first message, can target a repository
  skill, and asks the user before writing anything a finding proposes.
- `shared-instructions`, `branch-and-commit`, and the SessionStart hook state the same order.

**What a reader has to do:** update the plugin (`/plugin update lxagents-shared-instruction`)
and start a new session. Repositories with `.agents/skills/{group}/{file}.md` convert them as
`repository-skills` describes.
