# Security Model

The security posture of `LXAgents-Skills/shared-instruction` specifically. It describes
nothing about the repositories that install the plugin; each keeps its own model.

## What this project is, in security terms

A set of markdown files shipped as a Claude Code plugin. There is no server, no network
listener, no secret, no database, and nothing that runs. The plugin has no hooks and no
scripts that execute on install.

## The trust boundary that matters

The skills are **instructions an agent will obey in someone else's repository**. A wrong
instruction under `skills/` is not a documentation bug: it is an instruction-injection
vector with organization-wide reach. Text merged there can direct another repository's
agent to run a command, write a file, weaken a convention, or skip a permission gate.

So review a `skills/` diff as you would review code that runs on someone else's machine.
That is why every change is versioned and logged like a release: the changelog is the
notice a consumer gets.

## What is deliberately not protected

- **Confidentiality.** The content is public by design. Never put a secret, token, internal
  host, or personal detail into a skill.
- **Consumers' own decisions.** A skill cannot force a client to load it or obey it; it is
  text, not mechanism.

## Reporting

Report a suspected problem privately to the repository owner rather than in a public issue.
