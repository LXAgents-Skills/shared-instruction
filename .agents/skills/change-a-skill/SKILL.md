---
name: change-a-skill
description: Add, rename, change, or remove a skill under skills/. Use it for every edit to a published skill.
metadata:
  tags: agents/skill area/plugin
  updated: "2026-12-05"
---

# Change a Skill

## Steps

1. Work in `skills/{skill-name}/SKILL.md`. The folder name is the skill's `name`, lowercase kebab-case, at most 64 characters.
2. Keep the frontmatter to `name` and `description`. The description says what the skill is and when to use it, on one line, at most 1024 characters, with no angle brackets: it is the skill's only trigger.
3. A skill stands alone: when it needs another skill's fact, state the fact in a sentence. Never name another skill; only `auto` lists skills.
4. Add or update the skill's entry in `skills/auto/SKILL.md` (title, id, description word for word, trigger, untrigger), and every other copy listed in [[skill-text-copies]], in the same commit.
5. Run [Validate the Plugin](../validate-plugin/SKILL.md). A merged change is a release, see [[skill-publishing]].
