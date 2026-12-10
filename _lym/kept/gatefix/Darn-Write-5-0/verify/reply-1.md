# Gate fixer reply

## Fixed

- `internal/gitrepo.TestCherryPick/a_pick_whose_commit_step_fails_returns_git's_error_with_the_pick_in_progress`:
  the step made the commit fail with a `prepare-commit-msg` hook in `.git/hooks`.
  Since 71ad338bb, git takes `core.hooksPath` from its own directory, so that hook never runs and the pick succeeded.
  The step now fails the commit with a held `refs/heads/main.lock`.
  The change still applies, the ref update fails, and the step removes the lock before the abort.
  The assertions are unchanged: a wrapped `*gitexec.GitError`, the pick left in progress, and HEAD restored after the abort.
  Commit 8c4c27560.

## Left

None. `lym gate test --gate darn-write` passes in tier1 and tier0, and the worktree is clean.
