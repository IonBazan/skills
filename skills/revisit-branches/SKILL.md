---
name: revisit-branches
description: List the branches on the user's fork and suggest what to do with each one - delete, rebase, open a PR upstream or leave alone - with links to related PRs. Use when the user wants to clean up or revisit fork branches, or asks which ones are merged, outdated or ready for a PR. Only reports, doesn't change any branches.
---

# Revisit branches

Fetch the fork and upstream, match each fork branch with its upstream PRs, and suggest one action per branch. Don't delete, rebase, push or open anything.

Skip the default branch and copies of upstream branches.

## Suggested actions

- **Delete**: the PR was merged and the branch has no commits added after it. Compare the branch with the PR's head commit. Git often doesn't see squashed or rebased PRs as merged. Also suggest this when the same change landed another way.
- **Rebase**: the PR is open, or the work is still useful, but the branch conflicts with its target or is far behind.
- **Open PR**: no PR yet, the work looks finished, applies cleanly and isn't already covered upstream.
- **Wait**: the PR is open and up to date. Mention requested changes or failing checks.
- **Decide**: anything unclear, such as a closed PR, commits added after a merge, unfinished work, or changes only meant for the fork. Say what needs deciding.

Compare each branch with the one it targets, which isn't always the default. Hundreds of extra commits usually mean the wrong target.

## Output

A table grouped by action, with the branch, last commit date, PR link and a short reason. Put branches that need the user's attention first and safe deletions last.
