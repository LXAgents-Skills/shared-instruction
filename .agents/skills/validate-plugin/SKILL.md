---
name: validate-plugin
description: Check the manifests, every skill, and the agent docs before committing. Use it before every commit that touches skills/, .claude-plugin/, AGENTS.md, or .agents/.
metadata:
  tags: agents/skill area/plugin
  updated: "2026-12-05"
---

# Validate the Plugin

## Steps

1. Run `./scripts/validate.sh` from the repository root. It checks both manifests, every `skills/*/SKILL.md` (frontmatter, `name` equal to the folder, description length), and frontmatter on line 1 of every agent doc.
2. Run `claude plugin validate .` and read every error and warning.
3. Fix each failure, then run both again until they pass. Record a new warning in [[known-issues]].

See [[plugin-layout]] for what each manifest holds.
