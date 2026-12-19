---
name: auto
description: The index of every skill in the lxagents-shared-instruction plugin - title, id, description, trigger and untrigger - read at the start of every session so each skill is read only when its trigger is true and its untrigger is false. Use this skill at the start of every session, before choosing which skill to read, and whenever a skill in this plugin is added, renamed, redescribed or removed.
---

# Auto

This plugin holds the organization's shared agent conventions: planning, branching, commits, pull and merge requests, versioning, documentation, code, GitHub and GitLab, and document formats. It is active in every session, in every repository.

Every skill in this plugin stands alone and never names another. This index is the one place
that lists them together. Read a skill from where it is installed when its trigger is true
and its untrigger is false, and never copy its content anywhere.

## Standing rules

- Before any request that writes a file, commits, or changes state, read `shared-instructions` and follow its mandate and permission gates.
- On every task that changes anything, however small, read three skills in this order, each time, from where they are installed: `plan-creator` when the task arrives; `branching-strategy` while the task list is written, to name every branch in it; `commit-conventions` once the plan is approved, before the first change.
- Keep `discovery-protocol` active from the first message of every task: propose any rule, shared skill, or repository skill you think should exist, and ask before writing it.
- Read every other skill when its trigger is true and its untrigger is false.
- Use skills where they are installed. Never copy their content into a repository.

## Skills

### Anthropic Agent Skills

- **Id:** `lxagents-shared-instruction:anthropic-agent-skills`
- **Description:** How Anthropic's Agent Skills format works — the frontmatter fields a skill may and may not carry, the naming and length limits, the on-disk layout, and how a skill actually gets triggered. Use this skill every time before you write or review a SKILL.md.
- **Trigger:** You write or review a `SKILL.md`.
- **Untrigger:** The task does not write or review a `SKILL.md`.

### Branch and Commit

- **Id:** `lxagents-shared-instruction:branch-and-commit`
- **Description:** The standing branch-and-commit loop — always active, so the user never has to restate the convention. Use this skill whenever you are about to run the whole branch, commit, push and pull request loop as one procedure.
- **Trigger:** You are about to run the whole branch, commit, push and pull request loop as one procedure.
- **Untrigger:** You only name one branch or write one commit message.

### Branching Strategy

- **Id:** `lxagents-shared-instruction:branching-strategy`
- **Description:** One task, one branch — naming as {type}/{primary-noun}, release/{version} for the release task, no tool-preset prefixes or session identifiers, stacked in dependency order. Use this skill every time you plan a task, while writing the task list and before it is presented, so every task's branch is named by it; and again before you create, rename, or stack a branch, including release/{version}, in any repository.
- **Trigger:** You plan a task, while writing the task list and before it is presented, and before you create, rename, or stack a branch, including `release/{version}`.
- **Untrigger:** The task creates no branch and the plan names none.

### Change Propagation

- **Id:** `lxagents-shared-instruction:change-propagation`
- **Description:** A change to code or structure updates the documentation describing it, in the same commit, and proposes the instructions it made stale. Use this skill whenever you change code, configuration or structure that any document describes, before you commit.
- **Trigger:** You change code, configuration, or structure that any document describes, before you commit.
- **Untrigger:** No document describes what you changed.

### Changelog Creator

- **Id:** `lxagents-shared-instruction:changelog-creator`
- **Description:** Maintains wiki/logs/{Major}/{Minor}/{Patch}/ release notes — the version directory shape, the changelog sections, and the digest cut at each release. Use this skill whenever you record a release or write a CHANGELOG.md under wiki/logs/, including the release task at the end of any plan, even if the user only says ship it or bump the version.
- **Trigger:** You record a release or write a `CHANGELOG.md` under `wiki/logs/`.
- **Untrigger:** The user has not asked for a release and no changelog is being written.

### Code Optimization

- **Id:** `lxagents-shared-instruction:code-optimization`
- **Description:** Keep every file, class and function to one responsibility in any language, and audit a codebase for SRP, coupling and structure. Use this skill whenever you write, move or review code in any language, and whenever you are asked to optimize, clean up or refactor.
- **Trigger:** You write, move, or review code in any language, or you are asked to optimize, clean up, or refactor.
- **Untrigger:** The task changes no code.

### Code Review

- **Id:** `lxagents-shared-instruction:code-review`
- **Description:** How to review code for what actually goes wrong — correctness, boundaries, and silent failures — rather than for style a formatter already owns. Use this skill every time before you review a change or ask for a review.
- **Trigger:** You review a change or ask for a review.
- **Untrigger:** You are not reviewing or requesting a review of code.

### Commit Conventions

- **Id:** `lxagents-shared-instruction:commit-conventions`
- **Description:** Conventional Commits for commit messages — format, scope, body, the no-session-trailer rule, and what rides in the same commit. Use this skill every time a plan is approved, before the first change of the work, and check each commit message against it as you write it, in any repository, even for a one-line change.
- **Trigger:** A plan is approved, before the first change of the work, and whenever you write a commit message.
- **Untrigger:** The task produces no commit.

### Directories

- **Id:** `lxagents-shared-instruction:directories`
- **Description:** The placement authority for files outside AGENTS.md and .agents/ — the human wiki/, release logs under wiki/logs/{Major}/{Minor}/{Patch}/, the untracked working plan, and the algorithm for placing any new file. Use this skill whenever you decide where a new file or folder goes, or which documentation tree a page belongs in.
- **Trigger:** You decide where a new file or folder goes, or which documentation tree a page belongs in.
- **Untrigger:** The path is already fixed and no new file or folder is created.

### Discovery Protocol

- **Id:** `lxagents-shared-instruction:discovery-protocol`
- **Description:** How to handle a rule you think should exist — propose it, never self-apply it; what is gated, and where the canonical block is copied. Use this skill on every task the user gives, from the first message, and whenever you notice a rule that should exist or are about to add one to an instruction file or a repository skill.
- **Trigger:** Every task the user gives, from the first message, and whenever you notice a rule that should exist or are about to add one to an instruction file or a repository skill.
- **Untrigger:** Never untriggered during a task: it stays active until the task ends.

### Word Documents

- **Id:** `lxagents-shared-instruction:docx`
- **Description:** How .docx actually works — the OOXML package, why Word reports a file as corrupt, and how to build, read, and modify documents without breaking them. Use this skill whenever a task reads, produces or edits a .docx file, before writing any code that touches Word files.
- **Trigger:** A task reads, produces, or edits a `.docx` file, before writing any code that touches Word files.
- **Untrigger:** The task touches no `.docx` file.

### Gate Enforcement

- **Id:** `lxagents-shared-instruction:gate-enforcement`
- **Description:** A permission gate written as instruction text is kept by the reading agent's compliance, not by a mechanism — how to tell the two apart, and what to say about one when writing it. Use this skill whenever you document a permission gate, or judge whether a gate is a mechanism or only the reader's compliance.
- **Trigger:** You document a permission gate, or judge whether a gate is a mechanism or only the reader's compliance.
- **Untrigger:** You are not writing about or judging a permission gate.

### Git Hosting Common

- **Id:** `lxagents-shared-instruction:git-hosting-common`
- **Description:** The concepts every git host shares — forges, refs, review requests, CI status, and the vocabulary differences between GitHub and GitLab. Use this skill whenever you work across GitHub and GitLab, or a word such as review request or pipeline means different things on the two.
- **Trigger:** You work across GitHub and GitLab, or a word such as review request or pipeline means different things on the two.
- **Untrigger:** The work is on one host and no term is ambiguous.

### GitHub Actions

- **Id:** `lxagents-shared-instruction:github-actions`
- **Description:** Reading and triggering GitHub Actions — run status, workflow files, re-running, and why all checks passed is not the same as mergeable. Use this skill whenever you read or trigger workflow runs, or need to know whether checks make a pull request mergeable.
- **Trigger:** You read or trigger workflow runs, or need to know whether checks make a pull request mergeable.
- **Untrigger:** The repository is not on GitHub or no workflow run is involved.

### GitHub API

- **Id:** `lxagents-shared-instruction:github-api`
- **Description:** The GitHub REST and GraphQL APIs as reached through gh api — pagination, versioning, conditional requests, and the errors that look like something else. Use this skill whenever you need a GitHub endpoint that gh does not wrap, through gh api.
- **Trigger:** You need a GitHub endpoint that `gh` does not wrap, through `gh api`.
- **Untrigger:** A `gh` subcommand already covers the operation.

### GitHub Authentication

- **Id:** `lxagents-shared-instruction:github-authentication`
- **Description:** How the gh CLI authenticates, the GITHUB_TOKEN shadowing trap in Codespaces, and what happens when authentication silently fails. Use this skill every time before any gh or GitHub API call.
- **Trigger:** Before any `gh` or GitHub API call.
- **Untrigger:** No GitHub call is made.

### GitHub Issues

- **Id:** `lxagents-shared-instruction:github-issues`
- **Description:** Creating, searching, and managing GitHub issues and labels with the gh CLI — including the issue and pull request API overlap that makes one endpoint serve both. Use this skill whenever you create, search or manage GitHub issues or labels.
- **Trigger:** You create, search, or manage GitHub issues or labels.
- **Untrigger:** The issue is on GitLab or you do not touch issues.

### GitHub Pull Requests

- **Id:** `lxagents-shared-instruction:github-pull-requests`
- **Description:** Creating, reading, reviewing, and merging GitHub pull requests with the gh CLI — draft state, merge methods, and the checks that gate a merge. Use this skill whenever you create, read, review or merge a GitHub pull request.
- **Trigger:** You create, read, review, or merge a GitHub pull request.
- **Untrigger:** The request is a GitLab merge request or you do not touch pull requests.

### GitHub Releases

- **Id:** `lxagents-shared-instruction:github-releases`
- **Description:** Cutting and inspecting GitHub releases with the gh CLI — tags, drafts, prereleases, and generated assets. Use this skill whenever you cut or inspect a GitHub release, tag, draft or prerelease.
- **Trigger:** You cut or inspect a GitHub release, tag, draft, or prerelease.
- **Untrigger:** The user has not asked for a release and none is inspected.

### GitHub Repositories

- **Id:** `lxagents-shared-instruction:github-repositories`
- **Description:** Inspecting and managing GitHub repositories with the gh CLI — settings, defaults, branch protection, collaborators, and the operations that are not reversible. Use this skill whenever you inspect or change GitHub repository settings, branch protection or collaborators.
- **Trigger:** You inspect or change GitHub repository settings, branch protection, or collaborators.
- **Untrigger:** The work does not read or change repository settings.

### GitHub Token Access Guide

- **Id:** `lxagents-shared-instruction:github-token-access-guide`
- **Description:** Why gh and git fail with 403 or not accessible by integration in a Codespace, and the env -u GITHUB_TOKEN fix that makes the credential you already have get used. Use this skill as soon as gh or git fails with 403 or not accessible by integration, and before a first write to GitHub from a Codespace.
- **Trigger:** `gh` or `git` fails with 403 or not accessible by integration, and before a first write to GitHub from a Codespace.
- **Untrigger:** `gh` and `git` calls succeed or the host is not GitHub.

### GitLab API

- **Id:** `lxagents-shared-instruction:gitlab-api`
- **Description:** The GitLab REST and GraphQL APIs through glab api and curl — pagination, rate limits, URL-encoded paths, and the errors that mean something else. Use this skill whenever you need a GitLab endpoint that glab does not wrap, through glab api or curl.
- **Trigger:** You need a GitLab endpoint that `glab` does not wrap, through `glab api` or `curl`.
- **Untrigger:** A `glab` subcommand already covers the operation.

### GitLab Authentication

- **Id:** `lxagents-shared-instruction:gitlab-authentication`
- **Description:** How glab and the GitLab API authenticate — tokens, scopes, self-hosted instances, and the failures that look like something else. Use this skill every time before any glab or GitLab API call.
- **Trigger:** Before any `glab` or GitLab API call.
- **Untrigger:** No GitLab call is made.

### GitLab CI

- **Id:** `lxagents-shared-instruction:gitlab-ci`
- **Description:** GitLab CI/CD — pipelines, jobs, the .gitlab-ci.yml file, pipeline sources, and why a pipeline can be structurally unable to run. Use this skill whenever you read or fix a GitLab pipeline, a job, or a .gitlab-ci.yml file.
- **Trigger:** You read or fix a GitLab pipeline, a job, or a `.gitlab-ci.yml` file.
- **Untrigger:** The repository does not use GitLab CI.

### GitLab Issues

- **Id:** `lxagents-shared-instruction:gitlab-issues`
- **Description:** GitLab issues and the things GitHub has no equivalent for — epics, issue types, iteration, weight, and boards. Use this skill whenever you work with GitLab issues, epics, boards, weight or iterations.
- **Trigger:** You work with GitLab issues, epics, boards, weight, or iterations.
- **Untrigger:** The issue is on GitHub or you do not touch issues.

### GitLab Merge Requests

- **Id:** `lxagents-shared-instruction:gitlab-merge-requests`
- **Description:** Creating, reviewing, and merging GitLab merge requests — draft state, pipelines, approvals, and the iid-versus-id distinction that produces wrong answers. Use this skill whenever you create, review or merge a GitLab merge request.
- **Trigger:** You create, review, or merge a GitLab merge request.
- **Untrigger:** The request is a GitHub pull request or you do not touch merge requests.

### GitLab Repositories

- **Id:** `lxagents-shared-instruction:gitlab-repositories`
- **Description:** GitLab projects and groups — namespaces, visibility, permissions, protected branches, and the operations that are not reversible. Use this skill whenever you inspect or change a GitLab project or group, its visibility, permissions or protected branches.
- **Trigger:** You inspect or change a GitLab project or group, its visibility, permissions, or protected branches.
- **Untrigger:** The work does not read or change project settings.

### GitLab Self-Runner Install

- **Id:** `lxagents-shared-instruction:gitlab-self-runner-install`
- **Description:** Install, register and run a self-managed GitLab runner with the docker executor on a Linux machine or a Codespace, so pipelines run without shared-runner compute minutes - token handling, config.toml, project settings, and the failures in the order they appear. Use this skill whenever a GitLab pipeline fails with ci_quota_exceeded or out of compute minutes, or when you set up, register, configure or debug a self-hosted GitLab runner.
- **Trigger:** A GitLab pipeline fails with `ci_quota_exceeded` or out of compute minutes, or you set up, register, configure, or debug a self-hosted GitLab runner.
- **Untrigger:** Pipelines run on shared runners without quota problems.

### Information Creator

- **Id:** `lxagents-shared-instruction:information-creator`
- **Description:** Creates and maintains documentation — routes every page by audience first and never mirrors a fact between two places. Use this skill whenever you write, move or change documentation in any repository, even a single page, and before deciding where a documentation fact belongs.
- **Trigger:** You write, move, or change documentation in any repository, even a single page, and before deciding where a documentation fact belongs.
- **Untrigger:** The task changes no documentation.

### Instruction Creator

- **Id:** `lxagents-shared-instruction:instruction-creator`
- **Description:** Writes instruction files — decide where the rule belongs, confirm it is new, write it testable, register it, wire its trigger. Use this skill whenever you write or change a rule or an instruction file, and before adding any new rule to a repository.
- **Trigger:** You write or change a rule or an instruction file, and before adding any new rule to a repository.
- **Untrigger:** No rule or instruction file is written or changed.

### MCP Builder

- **Id:** `lxagents-shared-instruction:mcp-builder`
- **Description:** How to build an MCP server that is actually usable — the four phases from research to evaluations, the transport and handshake decisions, tool declarations with schemas and annotations, and the design mistakes that make a server slow or unusable. Use this skill whenever you write, extend or review an MCP server.
- **Trigger:** You write, extend, or review an MCP server.
- **Untrigger:** You only use an MCP server someone else built.

### MCP Server

- **Id:** `lxagents-shared-instruction:mcp-server`
- **Description:** What to do when handed an MCP server, plugin or skill — use it in place, never install, vendor, or record it in a repository — and how to diagnose a registered connector that resolves no tools. Use this skill whenever you are handed an MCP server, a plugin or a skill, and whenever a registered connector resolves no tools.
- **Trigger:** You are handed an MCP server, a plugin, or a skill, or a registered connector resolves no tools.
- **Untrigger:** You are building an MCP server of your own.

### Model Naming Convention

- **Id:** `lxagents-shared-instruction:model-naming-convention`
- **Description:** Every stored model identifier is {platform}/{model}, lowercase — the format, the normalization, and how to build one for a direct API call. Use this skill every time before you store a model identifier, in any model_name column or field.
- **Trigger:** Before you store a model identifier, in any `model_name` column or field.
- **Untrigger:** No model identifier is stored.

### No Session Links

- **Id:** `lxagents-shared-instruction:no-session-links`
- **Description:** Never record an assistant or tool session link — what counts, why, what to write instead, and verifying the artifact after you post it. Use this skill every time before you write anything that will be committed or posted, such as a commit, branch, tag, pull request, comment, or file.
- **Trigger:** Before you write anything that will be committed or posted: a commit, branch, tag, pull request, comment, or file.
- **Untrigger:** Nothing leaves the conversation.

### PDF

- **Id:** `lxagents-shared-instruction:pdf`
- **Description:** How the PDF format actually works and how to read, write, merge, split, and fill it — the object model, why text extraction is lossy, and what each common operation really does. Use this skill whenever a task reads, produces, merges, splits or fills a .pdf file.
- **Trigger:** A task reads, produces, merges, splits, or fills a `.pdf` file.
- **Untrigger:** The task touches no `.pdf` file.

### Plan Creator

- **Id:** `lxagents-shared-instruction:plan-creator`
- **Description:** What a task becomes — plan, record, branch, release — plus intake, the plan gate, the record, the release task and tag, stacked branches, the fixed order of plan, branch names and commit format, and the working plan kept outside every repository at {HOME}/.agents/plans/{plan-id}/. Use this skill every time the user gives you a task that will change a file, a branch, or any state, before any file is written or any branch is created, even for a one-line change and even when the user never asks for a plan.
- **Trigger:** The user gives a task that will change a file, a branch, or any state, before any file is written or any branch is created, even for a one-line change.
- **Untrigger:** The request changes nothing: reading a file, answering a question, explaining code.

### Pull Request Template

- **Id:** `lxagents-shared-instruction:pull-request-template`
- **Description:** Pull request title rules (human-readable, never a commit prefix) and the Overview and Summary body with Added, Modified and Deleted only when they have changes. Use this skill every time before you open a pull request or edit a pull request title or body.
- **Trigger:** Before you open a pull request or edit a pull request title or body.
- **Untrigger:** No pull request is opened or edited.

### Repository

- **Id:** `lxagents-shared-instruction:repository`
- **Description:** Rules for a workspace root — the non-repository root, the Proxy Rule, the folder layout, the never-install rule, and what must not be introduced there. Use this skill whenever you work at a workspace root that holds several repositories, or need to know what must not be introduced there.
- **Trigger:** You work at a workspace root that holds several repositories, or need to know what must not be introduced there.
- **Untrigger:** You work inside one repository.

### Repository Skills

- **Id:** `lxagents-shared-instruction:repository-skills`
- **Description:** The shape of a repository's own skills - one real skill folder per procedure at .agents/skills/{skill-name}/SKILL.md, written only for that repository and unusable in any other, loaded only when it is named. Use this skill before you write anything into a repository's .agents/skills/, and whenever you create, convert, rename, move, or review a file there, or decide whether a procedure belongs there or in a shared skill plugin; it forbids copying any plugin skill there.
- **Trigger:** Before you write anything into a repository's `.agents/skills/`, and whenever you create, convert, rename, move, or review a file there.
- **Untrigger:** The work does not touch `.agents/skills/`.

### Security Creator

- **Id:** `lxagents-shared-instruction:security-creator`
- **Description:** Writes security files — the three destinations, one concern per file, and the structure every security page follows. Use this skill whenever you write or change a security file, such as a policy, a threat model, or a security procedure.
- **Trigger:** You write or change a security file: a policy, a threat model, or a security procedure.
- **Untrigger:** The task writes no security file.

### Shared Instructions

- **Id:** `lxagents-shared-instruction:shared-instructions`
- **Description:** The always-on task and git workflow mandate — what applies to every request without a trigger, and the three permission gates (plan, pull request, merge). Use this skill for every request that will write a file, commit, or change state, before the first change.
- **Trigger:** Every request that will write a file, commit, or change state, before the first change.
- **Untrigger:** The request changes nothing.

### Skill Creator

- **Id:** `lxagents-shared-instruction:skill-creator`
- **Description:** How to work with an external MCP server, skill, plugin, or marketplace without vendoring it, and how to create a skill when a skill repository is the thing being built. Use this skill whenever the user hands you an MCP server, a skill, a plugin, a marketplace, or a clone of one, asks how an external tool works, or asks you to create or change a skill.
- **Trigger:** The user hands you an MCP server, a skill, a plugin, a marketplace, or a clone of one, asks how an external tool works, or asks you to create or change a skill.
- **Untrigger:** The task involves no external tool and no skill is created or changed.

### Technical Writing

- **Id:** `lxagents-shared-instruction:technical-writing`
- **Description:** How to write technical documentation that stays true — leading with the answer, one subject per page, and stating the source for anything that can change. Use this skill every time before you write or review any documentation page, README, guide, or changelog.
- **Trigger:** Before you write or review any documentation page, README, guide, or changelog.
- **Untrigger:** The task writes or reviews no documentation.

### Versioning

- **Id:** `lxagents-shared-instruction:versioning`
- **Description:** Never bump a version on your own initiative — what counts as a version carrier, how to propose a bump, and why instruction files carry no version at all. Use this skill every time before you touch anything that carries a version number, or when a change might deserve a bump.
- **Trigger:** Before you touch anything that carries a version number, or when a change might deserve a bump.
- **Untrigger:** Nothing carries a version and no bump is considered.

### Web Interface

- **Id:** `lxagents-shared-instruction:web-interface`
- **Description:** How to make a web interface look decided rather than defaulted — type scale, spacing rhythm, colour, and the few structural choices that carry most of the quality. Use this skill every time before you build or review any UI.
- **Trigger:** Before you build or review any UI.
- **Untrigger:** The task builds or reviews no UI.

### Work Summary

- **Id:** `lxagents-shared-instruction:work-summary`
- **Description:** Finished work is reported back — what changed, what was verified, what was not done, and what still needs a decision. Use this skill every time you are about to report finished work back to the user.
- **Trigger:** You are about to report finished work back to the user.
- **Untrigger:** The work is unfinished or no report is due.

### Spreadsheets

- **Id:** `lxagents-shared-instruction:xlsx`
- **Description:** How .xlsx works — the ZIP-of-XML package, shared strings, formulas versus cached values, and the styling that breaks round-trips. Use this skill whenever a task reads, produces or edits a .xlsx spreadsheet, before writing any code that touches one.
- **Trigger:** A task reads, produces, or edits a `.xlsx` spreadsheet, before writing any code that touches one.
- **Untrigger:** The task touches no `.xlsx` file.
