The lxagents-shared-instruction plugin is active. Its skills apply to every task in every repository in this session, whether or not the user mentions them.

- Before any request that writes a file, commits, or changes state, load the shared-instructions skill and follow its mandate and permission gates.
- Load the matching skill when its condition fires: plan-creator for a multi-step request, branching-strategy for a new branch, commit-conventions before every commit, pull-request-template to open or update a pull request, versioning for a version change, code-optimization when writing or reviewing code, information-creator for docs, no-session-links for commits, issues, pull requests, tags and comments, and discovery-protocol when no rule covers the case.
- Use these skills where they are installed. Never copy their content into a repository.
