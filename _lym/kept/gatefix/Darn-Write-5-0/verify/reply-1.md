# Gate fixer reply

Fixed nothing: no commit, and the worktree is clean.

## Left: `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (guard `darn-guards`, tier1)

It flags `lymtemp.SessionDir` and `writeSessionOwner` in `internal/lymtemp/session.go`.
`lym gate test --gate darn-guards` still fails on both.

The revert did not cause it.
`50a312b15` "Remove the tent around the code lym runs in a worktree" removed the only production call, in `internal/tenting/tenting.go`.
That commit is the first parent of the reverted `77ef2fb2f`.
`git diff 77ef2fb2f^1 HEAD` shows no change under `internal/lymtemp`, `internal/tenting` or `cmd/lym`,
and `main` and `origin/main` are at `77ef2fb2f`, with no later fix.

No allowlist entry is stale: nothing was moved or renamed, the caller was removed.

Why it is left: the decision record says "Change nothing else: no clean-up, no rewording, no new test."
The added answerer decision covers only the three comment lines.
Both ways to clear it need a new decision:

1. Delete `SessionDir`, `writeSessionOwner` and the tests or test cases that only drive them (`TestSessionDir` and the other uses in `internal/lymtemp/root_unix_test.go`).
   The sweep code for session directories in `session.go` may then be dead in practice and needs a look.
2. Add the two functions to `testOnlyCodeAllowed` in `cmd/lym/testonlycode_linux_test.go`.

It can also be fixed on `main` by its own task and then picked up here.
This conflicts with the record's "Every gate passes", so the parent has to choose.

## Other checks

- `lym gate test --gate darn-write` passes: tier1 43774 passed, 0 failed, 96 skipped.
- That call did not run the changed tier0 test `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, and I did not run it separately.
