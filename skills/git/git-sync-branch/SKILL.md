---
name: git-sync-branch
description: Only on explicit git-sync-branch invocation, rebase the current branch onto a local base without moving the base or contacting remotes.
---

# Sync the current branch

Deliver a clean, checked-out topic branch containing the original local base. Keep the base fixed. Work offline throughout (`GIT_NO_LAZY_FETCH=1`, `GIT_LFS_SKIP_SMUDGE=1`). Require needed Git and LFS objects locally and offline-safe filters and hooks; report missing prerequisites rather than fetching or bypassing hooks.

Use `main` by default, the first positional base if supplied, or the last explicit `--base` or `--onto` (space or `=`). Reject missing values and unknown local branches. Record both starting SHAs and the current branch. Require distinct local branches, a clean index and worktree, and no operation in progress.

If the base is not already an ancestor, warn about published history at risk. Before rebasing, rule out collisions between ignored local files and paths in the base or replayed trees, including file/directory conflicts. Leave collisions untouched. Check `<base-sha>..HEAD` for merges: require an agreed preservation plan and verify merge resolutions survive. For linear history rebase only the topic with `git rebase --no-update-refs <base-sha>`. Preserve messages and restore required LFS content from local storage.

On conflict, show the commit, paths and competing changes. Unless already authorized, ask once whether to reconcile both sides through subsequent commits, abort this rebase or leave it for the user.

Diagnose errors against current state. Correct safe invocation mistakes and resume from the first unmet condition; preserve unresolved state and report the original error if further work requires permission or unavailable evidence.

Verify `git merge-base --is-ancestor <base-sha> HEAD`, unchanged base, original branch checked out, no pending operation and clean status, even for a no-op. Report both final SHAs, dropped commits or flattened merges and known upstream divergence.
