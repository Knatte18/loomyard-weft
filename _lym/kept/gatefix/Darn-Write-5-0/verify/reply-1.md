# Gate fixer reply

## Left: `cmd/lym.TestMutationRecord_FabricengineProductionSource`

The guard reads only `internal/fabricengine/destroy.go`.
It fails because it can no longer find `func removeWorktreeLeftover(rec *Mutations, ` there.

Cause: commit 16574701c ("Make a leftover worktree directory owner-writable before removing it again") moved `removeWorktreeLeftover` from `destroy.go` into the new `internal/fabricengine/leftoverremove.go`.
It kept the leading `rec *Mutations` parameter.
In the same commit it changed the function's behaviour (a permission failure now runs `makeTreeOwnerWritable` and retries), and it cut `destroy.go`'s file-length ratchet to 2903.
The commit left the guard's row in `cmd/lym/destructiveguard_test.go:138` unchanged.

I can't tell whether the entry is stale or the guard caught a real fault, so I changed neither:

- The entry looks stale because the executor still takes `rec` and records `KindPathRemoved`.
  The destructive primitive it calls, `removeContainedPath`, is still in `destroy.go`.
- The guard looks right because the mutation record section of `internal/fabricengine/doc.go` says "the executors in destroy.go record their own kinds".
  The guard's own doc and message also require every executor to be in `destroy.go`.
  `PATTERN-fabric-boundary` names `removeWorktreeLeftover` as one of the destruction chokepoint's executors.
  The move also changed behaviour, so the "moved and kept its behaviour" case for updating an entry does not apply cleanly.

There are two ways to clear it, and either one needs a decision this run doesn't make:

1. **Treat the entry as stale.** Give each row of `destructiveGuardRecordingExecutors` the file it is declared in, have the test read that file, and point the `removeWorktreeLeftover` row at `internal/fabricengine/leftoverremove.go`.
   Then update the doc.go sentence and the guard's comments so they no longer say every executor lives in `destroy.go`.
2. **Treat it as a real fault.** Move `removeWorktreeLeftover`, `leftoverSeam`, `leftoverRemoveAttempts` and the owner-writable helpers back into `destroy.go`.
   `destroy.go` is exactly at its ratchet of 2903 lines, so this needs either a higher ratchet entry in `cmd/lym/filelength_test.go` (a loosened limit) or moving other code out of `destroy.go`.

No commits made; the worktree is clean.
I did not run `lym gate test --gate darn-write`, since no fix was made.
