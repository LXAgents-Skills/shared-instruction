---
name: Skill Content Security
description: The security rules for this repository - its published skills are the attack surface, and a security context never crosses repositories.
tags:
  - agents/domain
  - area/security
related:
  - "[[skill-publishing]]"
source-paths:
  - skills/
  - wiki/security/security-model.md
updated: 2026-12-04
---

# Skill Content Security

The facts of this repository's security model are in `wiki/security/security-model.md`. This file holds only what an agent must do.

## Rules and Invariants

- **A security context belongs to exactly one repository.** State which repository a security claim is about. Never apply a mitigation, threat model, or checklist from another repository without re-deriving it here, and never copy a security page between repositories.
- **The published skills are the attack surface.** Before committing a change under `skills/`, confirm it cannot direct another repository's agent to run a command it would not otherwise run, weaken a convention, skip a permission gate, or write a secret or a session link anywhere.
- **No credentials in this repository.** It has no runtime and reads no secret. A real token in a file, fixture, or commit is a decision for the owner, not an edit.
- **Nothing in this repository is confidential.** Every skill is public text. Making any of it non-public needs a different delivery mechanism; raise it with the owner rather than deciding it.

> [!warning] Escalate, do not decide
> A finding in a skill that is already released reaches every installed plugin on its next update. The fix is a release with an explicit **Consumers must** line, and the version needs the owner's approval.
