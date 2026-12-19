---
name: Skill Publishing
description: Why every change under skills/ is a release to every repository that installs the plugin, what belongs in skills/, and the release obligations that follow.
tags:
  - agents/domain
  - area/plugin
related:
  - "[[plugin-layout]]"
  - "[[skill-text-copies]]"
  - "[Cut a Release](../skills/cut-a-release/SKILL.md)"
source-paths:
  - skills/
  - .claude-plugin/plugin.json
  - wiki/logs/
updated: 2026-12-04
---

# Skill Publishing

`skills/` is the product. Every skill in it reaches every agent that installs the plugin, on its next update. There is no draft space inside `skills/`.

## The boundary

| Change to | Effect |
|---|---|
| `skills/**` | Published. Changes agent behaviour in every repository that uses the plugin. Ships in a release. |
| `.claude-plugin/plugin.json` | The version and the listing. Changing `version` is a version claim and needs the owner's approval. |
| `AGENTS.md`, `.agents/**` | This repository's agent docs. Published to nobody. |
| `wiki/**`, `README.md` | This repository's human documentation. Published to nobody. |

## What belongs in `skills/`

- A convention true for more than this repository. A fact true only of this repository goes in `.agents/`, never in a skill.
- Global content only: a skill never names this repository's paths, history, or state as if they applied elsewhere.
- Nothing that contradicts the `agents-memory` skill. That skill owns `AGENTS.md` and `.agents/**`; a skill here names it rather than restating or overriding it.

## Rules and Invariants

- A change under `skills/` reaches consumers in a release, and every plan ends with a release task on `release/{version}` and a `Release {version}` PR, even for one PR, and the owner names the PRs that are merged into it. The plan names the proposed version, and the owner's approval of the plan approves it. After the release PR merges, with the owner's yes, the tag `v{version}` is made. The release adds `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` with a **Consumers must** line. The procedure is [Cut a Release](../skills/cut-a-release/SKILL.md).
- Adding a skill is a minor change. Renaming or removing a skill is a major change, because a consumer that names it stops resolving it. The owner may choose a smaller number; the changelog then says so in its header, as `6.0.6` and `6.0.7` do.
- A skill's `description` is routing information: say what the skill is for and when to use it.
- A skill stands alone: it names no other skill. Only `skills/auto/SKILL.md` lists skills together, and `scripts/validate.sh` fails when another skill names one.
- When a skill is added, renamed, or removed, update the copies listed in [[skill-text-copies]] in the same commit.
