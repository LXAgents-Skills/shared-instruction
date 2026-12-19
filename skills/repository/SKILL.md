---
name: repository
description: Rules for a workspace root — the non-repository root, the Proxy Rule, the folder layout, the never-install rule, and what must not be introduced there. Use this skill whenever you work at a workspace root that holds several repositories, or need to know what must not be introduced there.
---

# Repository Rules

Rules that are true of **this** workspace only.

## Mode

This workspace is **standalone, permanently**.

Its own `AGENTS.md` and `.agents/` are its agent docs, in the layout the `agents-memory`
skill gives. The organization's conventions come from installed skills and plugins, which
are used where they live and never copied into the workspace. There is no shared set to
resolve, no `agents://` scheme, and no local copy of a convention to keep in step.

Consequences to keep in mind:

* **The agent docs are yours to edit**, and the `agents-memory` skill says how. A
  *missing* rule is still proposed to the owner, never self-applied.
* **The root is not a git repository, so these files have no version history.** Read
  before overwriting, and prefer a targeted edit to a rewrite when unsure.

## The root is the repository — and has no `.git`

**The root is the repository. It is the workspace itself: the thing that owns the
instruction set, holds the projects, and is the unit everything else is measured against.**
It has no `.git` folder, and never will — so it is **not a git repository**, and that is a
deliberate property of the architecture rather than something missing. For the
`agents-memory` skill it is one repository without version control, and each project
under `orgs/` or `Personal/` that has its own `.git` is a separate, nested repository with
its own agent docs.

**The two words mean different things here, and conflating them is what breaks a check.**

| "Repository" means | At the root | In a project folder |
|---|---|---|
| **The unit that owns a set of files** — the workspace, or one project | **Yes. This is it.** | Yes, that project |
| **A directory with a `.git` folder** — versioned history | **No, and never** | Yes, once the owner makes it one |

So a check that asks *"is this a repository?"* **has its answer at the root — yes**, and
must not then look for `.git/`, a HEAD, an origin, or a commit count. **A check whose answer
is "yes" and which then fails on a missing `.git` is the defect**, not the root. This is the
error that produced health checks that reported a clean tree as broken.

**What follows for git, and what does not.** Never run `git init`, `git commit -a`, or
`git clean` here: git would resolve to a **parent** directory rather than failing cleanly,
so the command lands somewhere nobody intended. Every git command runs from inside a project
folder. The git conventions (the `branching-strategy` and `commit-conventions` skills) apply
there, not here.

Three practical effects at this level:

* No branch, no commit, and no push. Work that needs them happens in a project folder,
  and its plan and record live in that project.
* `wiki/logs/` does not exist: no version, no release history.
* **`AGENTS.md` may be edited directly. Nothing protects it** — so read before overwriting,
  and prefer a targeted edit to a rewrite. There is no diff and no rollback here.

The root is not on GitHub or GitLab and never will be. **That is about the remote, not about
the ownership** — the projects under `orgs/{org}/` *are* published elsewhere, each on its own
forge.

## The Proxy Rule

`server.py` is **shared infrastructure**: the single proxy between Claude Desktop,
headless Claude Code, and OpenRouter. Both clients depend on it, so changes break things
that look unrelated.

It is no longer frozen. The original Iron Rule ("never edit `server.py`") was lifted on
2026-10-04, when `extract_auth_key` and the `/v1/*` route aliases were added so headless
Claude Code could use it too.

What replaced it:

* **Say what you're changing and why before you change it.** No drive-by refactors.
* It serves **two** clients with different contracts. Claude Desktop uses `/api/v1/*` and
  sends `Authorization: Bearer`. Claude Code (`claude -p`) uses `/v1/*` and sends
  `x-api-key` with no `Authorization` at all. **Don't collapse one into the other** —
  that is the exact bug that blocked the webhook bridge.
* **The tests that would pin this do not exist.** They were to be
  `tests/test_server_proxy.py` in the bridge project, covering both paths and both auth
  styles; `Personal/` is empty, so that project does not exist. Until they are written,
  **every edit here is verified by hand** — one `/api/v1/*` request with a Bearer token,
  one `/v1/*` with an `x-api-key` header.
* **Keep the Thai comments.** They explain intent the code alone doesn't.

## Folder layout

```
<root>/
  AGENTS.md      entry point + activation contract
  CLAUDE.md      imports AGENTS.md, for Claude Code
  README.md      human overview
  server.py      the shared proxy
  .agents/       agent docs (agents-memory layout); plans/ untracked
  wiki/          human documentation
  orgs/{org}/{repo}/  hosted project, one git repo each
  Personal/{project}/  un-hosted, local-only
```

The platform is **not** encoded in the path — the same `{org}` namespace exists on
github.com and gitlab.com, and a repo name is never reused across the two. Infer the
platform from the git remote, never from the folder name.

* Clone inside `orgs/{org}/` so the repo lands at `orgs/{org}/{repo}/`, deriving both
  names from the remote URL. If `orgs/{org}/{repo}/` already exists, stop and check for
  uncommitted work rather than cloning over it.
* A project folder is not a git repository until it is one — the root never is.
* Don't reorganize the top-level layout. Moving a project between `Personal/` and
  `orgs/{org}/` is the user's decision, not a cleanup step.

## No file names a location outside itself

**A path in a `.md` file is either relative to that file's own folder, or written `<root>`
— and `<root>` is defined here, once, as "the folder holding `AGENTS.md`."**

Nothing else. No absolute path, no home directory, no drive letter, no machine's folder
name. Write it that way rather than restating the definition, because
twenty-one references that each spelled out a folder name is how the folder name became
load-bearing in the first place.

**Why.** This workspace is meant to be copied somewhere else. `.agents/`, `AGENTS.md`,
`CLAUDE.md`, `README.md`, and `server.py` together work on any machine, under any folder
name, at any depth — **provided no file tells the reader where it was written.** A file
that says `MyProjects/` when the folder is called `work/` teaches the reader that these
files came from somewhere else, and they stop trusting the rest of it.

**The two failures are not equally loud**, which is why this is a rule rather than a
preference. A hardcoded path in a *command* breaks visibly — you get an error. A hardcoded
path in *prose* breaks silently: nothing fails, and a reader on another machine simply
concludes the setup is wrong. The silent one is the dangerous one, and it is the reason the
rule is not "avoid absolute paths in commands."

**This is one-file-one-scope applied to paths.** A file holds what belongs to its own
`name` — and a machine's layout belongs to no file. Same argument, same result.

**The accepted exceptions**, so the rule is not mistaken for absolute:

* `server.py` binding `127.0.0.1` — a network address, not a location on disk.
* A URL.
* A path inside a quoted example, where it is explicitly labelled as *this machine's* and is
  marked as an example — `wiki/guides/local-setup.md` is the one file that carries a real
  path, and it is a command a person runs by hand.

**When a command needs a directory**, do not hardcode one. Say "the folder holding
`AGENTS.md`", which resolves wherever the reader is.

## What must not be introduced here

* **No git repository at the root.** See above.
* **No generated output at the root — except `__pycache__/`, which is permitted.**
  Virtual environments, build output, and caches live inside the project that produces
  them. **`__pycache__/` is the one exception**, permitted by the owner on 2026-10-04: the
  root's only runnable code is `server.py`, and Python writes its bytecode cache beside the
  module it compiles. It is never committed — the root is not a repository — and it is not a
  precedent for a `.venv/`, `node_modules/`, or build output, which are still forbidden.
  Stated with its reasoning in the root
  `AGENTS.md` §Conventions.
* **No second human documentation tree.** `wiki/` is the one; the agent docs under
  `.agents/` follow the `agents-memory` skill.
* **No new root file.** The four root files are the whole set; anything else is a page in
  `wiki/`.
* **No loose page at the root of `wiki/`.** Every page lives inside a folder.
* **No third-party repository, and no installed capability of any kind.** See below.

## This workspace runs on plain files

**Everything the workspace owns is a file on disk** — its agent docs, plans, and human
documentation are text a person could read and edit with any editor. Conventions that come
from an installed skill, plugin, or MCP server are read from that source while you work,
and nothing of them is written into the workspace, so nothing here goes stale when
upstream moves.

## The never-install rule

**If you are handed the contents of an MCP server, a skill, a plugin, or a marketplace —
or a clone of one — you do not add it to this workspace, and you do not write it down
here either.** Use it where it lives; the `agents-memory` skill forbids recording its
content in a repository.

| What you were given | What you do instead |
|---|---|
| An installed skill or plugin, or a connected MCP server | Use it as it directs. |
| One that is not installed | Tell the owner how to install it at the user level, in their own client. |
| A repository, zip, or pasted source | Read it for the question in front of you; if the owner wants it on disk, give them the clone command to run outside this workspace's root. |
| A clone already sitting in the workspace | Report it to the owner as a finding. |

**Why.** A checkout at a non-git root cannot be versioned, so it drifts silently and
cannot be rolled back. It drags in a build system, a dependency tree, and a license
position this workspace never took on. And a copy of someone else's instructions changes
what an agent does here from outside anything reviewed, then goes stale when the original
moves.

**The boundary is not "is it useful".** It is *where it comes from*. Something you built
in `orgs/{org}/{repo}/` or `Personal/{project}/` is a project, and it belongs there — that
folder is a real repository and can hold dependencies. What is forbidden is a
capability sourced from outside this workspace being brought into the root.

**What still exists.** Skills and plugins installed at the *user* level, in the client's
own configuration, are none of this rule's business. They are not in this workspace. The
rule governs what enters the workspace, not what you already have.

## What copies to another machine

Copy `.agents/` and the four root files. **Do not copy `wiki/`.**

`wiki/` is the human documentation for one workspace on one machine: it names that
machine's paths, and two people running the same system want different documents of it.
`.agents/` is the opposite case — it is the thing that must read identically everywhere,
or two PCs hold two sets of agent docs that disagree about the same workspace.

| Travels | Stays |
|---|---|
| `.agents/` — the agent docs | `wiki/` — human documentation, written per machine |
| `AGENTS.md`, `CLAUDE.md`, `README.md` | `{HOME}/.agents/plans/` — in flight, and about one machine's work |
| `server.py` | any project under `Personal/` or `orgs/{org}/{repo}/` |

**An agent doc that names a `wiki/` page is fine; a rule that lives in `wiki/` is not.**
Such a reference resolves only where a `wiki/` exists. The dependency runs one way, and
that one-wayness is what makes the copy sound: the agent docs never depend on a document
that was not carried.

## Working agreements

* **Scope every task to exactly one project folder**, and say which one you are in before
  starting. The root is not code — there is nothing to build or test at the top level.
* **The agent sandbox has no outbound network.** npm, PyPI, and generic HTTPS all return
  403 through the proxy. Do not plan work that needs an install inside the sandbox; hand
  the user a command to run on the host instead.
* Never write a session link into any file, commit message, branch name, or comment.