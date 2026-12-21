---
name: git-finish-branch
description: Only on explicit git-finish-branch invocation, fast-forward a local base to the verified topic after approval and any requested smoke test.
---

# Finish the current branch

Deliver both local branches at the verified candidate, with the original topic still checked out. Preserve commit messages, hooks and branches. Do not push.

## Authorized target

Default to `main`. Accept a local branch or the last `--base` or `--onto` (space or `=`). Reject missing values and unknown bases. Preserve the smoke command after standalone `--` verbatim. A clear bare command such as `npm test` also works; clarify ambiguous branch/command text before treating it as executable.

Record distinct topic and base names, SHAs and checkout paths. Require clean worktrees and indexes with no operation in progress. If `origin` exists, inspect `git ls-remote --heads origin refs/heads/<base>` without updating refs. A remote tip must be a proven ancestor of or equal to the local base; otherwise request base synchronization or the missing evidence.

Obtain approval once for the base and path, affected commits, any published history rewrite, rebase and exact smoke command. Reuse approval only for an unchanged plan. Recheck refs, checkouts and clean state before mutation.

## Candidate and acceptance

If the base is not an ancestor, rule out collisions between ignored local files and paths in the base or replayed trees before rebasing, including file/directory conflicts. Leave collisions untouched. Check `<base-sha>..HEAD` for merges. Require an agreed preservation plan for merges and verify their resolutions survive. For linear history use `git rebase --no-update-refs <base-sha>`.

On conflict show the commit, paths and competing changes. Unless already authorized, ask once whether to reconcile both sides through subsequent commits, abort this rebase or leave it for the user.

Pin the candidate SHA. Require `git merge-base --is-ancestor <base-sha> <candidate-sha>` and exit zero from any approved smoke command run verbatim under normal permissions. Recheck the topic, candidate, original base, checkout paths and cleanliness. A failed smoke test or unexpected change invalidates approval: leave the state intact, report the discrepancy and seek a decision before retrying or restoring anything.

Advance only that unchanged base: `git merge --ff-only --no-overwrite-ignore <candidate-sha>` in its checkout, otherwise `git update-ref refs/heads/<base> <candidate-sha> <base-sha>`. Preserve local files, including ignored ones, on collision.

On failure inspect state, correct safe invocation mistakes and repeat affected checks. Preserve the original error and state if blocked. Never force an update or advance after a failed gate. Verify both refs equal the candidate, the topic remains checked out and status is clean. Report SHA, smoke result or omission, history changes and known upstream divergence.
