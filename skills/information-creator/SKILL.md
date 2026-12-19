---
name: information-creator
description: Creates and maintains documentation — routes every page by audience first and never mirrors a fact between two places. Use this skill whenever you write, move or change documentation in any repository, even a single page, and before deciding where a documentation fact belongs.
---

# Information Creator

Creates and maintains a repository's **human** documentation, and decides on every page
which audience it is for. Agent documentation — `AGENTS.md` and `.agents/**` — is written by the repository's agent-docs rules, not by this creator.

## Route by audience

Apply the audience test:

| The page is… | It goes to |
|---|---|
| Documentation a human contributor reads to understand or use the project | `wiki/{folder}/{file-name}.md`, plain Markdown, no frontmatter |
| A procedure, constraint, or framing that exists so an agent behaves correctly | The repository's agent docs, under `AGENTS.md` and `.agents/` |
| Wanted by both audiences | `wiki/`, with the agent docs pointing at it by path |

Both are **local to the repository that holds them**.

## Never mirror content between the two

**Facts live once, in `wiki/`.** The agent docs carry the agent-specific procedure or
framing and point at the human page for the underlying facts. If a page starts restating
another, delete the restatement and leave the reference. A duplicated fact is a fact that
will go stale on one side.

## Procedure

1. Apply the audience test.
2. Pick or create the right `wiki/` folder. If nothing
   fits, create one — lowercase kebab-case, a plain topic noun — and list it wherever the repository's folder layout is documented, in the same commit.
3. Write the page: one `#` H1, task-oriented, **real commands from this repository**. No
   placeholder pages full of TODOs — fewer, real pages.
4. Link it from `README.md` or the wiki page that leads to it, so a reader can reach it.
5. If the change is user-facing, check `README.md` still points at the right pages.
6. Commit.

## What this creator refuses

* Letting `README.md` grow past an overview. Detail that creeps in is moved down into
  `wiki/`.
* Writing instruction files or agent docs — those belong to other creators and to the repository's agent-docs rules.
* Creating a second human documentation tree beside `wiki/`, such as `docs/` or
  `documentation/`.

## Where this applies

The branch, commit, and pull request conventions are written
for a repository with a default branch. **The root here has no git at all**, so there is no
branch to create and no commit to make — root work is written directly and recorded in
its agent docs. The conventions apply inside `orgs/{org}/{repo}/`.
