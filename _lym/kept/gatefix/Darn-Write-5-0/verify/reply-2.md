# Gate fixer reply

Fixed nothing: no commit, and the worktree is clean.
The parent has to choose how to clear the failure below; another fixer run on the same record will leave it again.

## Left: `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (guard `darn-guards`, tier1)

It flags `lymtemp.SessionDir` and `writeSessionOwner` in `internal/lymtemp/session.go`.
`lym gate test --gate darn-guards` still fails on both.

The revert did not cause it.
`50a312b15` "Remove the tent around the code lym runs in a worktree" removed the only production call, in `internal/tenting/tenting.go`.
That commit is the first parent of the reverted `77ef2fb2f`.
`main` holds only `77ef2fb2f` on top of `50a312b15`, so it has no later fix.

No allowlist entry is stale: nothing was moved or renamed, the caller was removed.

It is left because the decision record says "Change nothing else: no clean-up, no rewording, no new test."
Its added answerer decision covers only the three comment lines.
Ways to clear it, each needing a decision:

1. Delete `SessionDir`, `writeSessionOwner` and the tests or test cases that only drive them, in `internal/lymtemp/root_unix_test.go`.
   The session-directory sweep in `session.go` and `sweep.go` would then judge only directories that earlier builds created, so it needs a look too.
2. Add the two functions to `testOnlyCodeAllowed` in `cmd/lym/testonlycode_linux_test.go`.
3. Fix it on `main` in its own task and pick it up here.

The record also says "Every gate passes", which cannot hold together with "Change nothing else" for this failure.

## Other checks

- `lym gate test --gate darn-write` passes: tier1 43774 passed, 0 failed, 96 skipped.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which that call does not run, passes under `--tier 0`.
