# Gate fixer reply

Fixed nothing: no commit, and the worktree is clean.

## Left: `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym`, `darn-guards`, tier1)

`lym gate test --gate darn-guards` still fails on `internal/lymtemp.SessionDir` and `internal/lymtemp.writeSessionOwner`.
Earlier fixer replies left the same failure, and no new decision answers it, so running this step again will not clear it.

- **Cause.**
  `50a312b15` "Remove the tent around the code lym runs in a worktree" removed the last production caller.
  `git diff 77ef2fb2f^1 HEAD` shows no change under `internal/lymtemp`, `internal/tenting` or the guard file.
  The guard's list holds no stale entry for these two functions: the caller was removed, not moved or renamed.
- **Why left.**
  The decision record says "Change nothing else: no clean-up, no rewording, no new test.",
  and its added decision allows only the comment-line fixes.
  Its "Every gate passes." cannot hold together with that limit, so the parent has to choose.
- **Ways to clear it.**
  1. Delete `SessionDir` and `writeSessionOwner`, and change the tests in `internal/lymtemp/root_unix_test.go` that call them.
     The sweep of session directories already on disk needs its own test setup then.
     This fits a widened decision here, or a separate task on `main`.
  2. Add both to `testOnlyCodeAllowed` in `cmd/lym/testonlycode_linux_test.go`.
     I advise against it: the list is for helpers shared by other packages' tests and for callers not yet written.

## Other checks

I did not run `lym gate test --gate darn-write`, since I changed nothing.
