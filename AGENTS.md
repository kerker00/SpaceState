# Agent instructions

## Version and build number before every PR

Before every `gh pr create`, run
`python3 ~/.claude/skills/sync-build-version/sync_version.py --base <PR base branch>`.
It sets `MARKETING_VERSION` to the release named in the branch name (never
lower) and `CURRENT_PROJECT_VERSION` to one above the base branch. Commit the
resulting `project.pbxproj` change with the PR and state `Version X (N)` in the
PR description. If the script prints a `Note:` line or a version you did not
expect, ask the owner first. Owner decision of 2 December 2026: App Store
Connect rejects a build number that was already uploaded.
