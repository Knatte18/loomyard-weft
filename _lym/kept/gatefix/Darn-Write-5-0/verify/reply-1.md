Fixed both failures; none left.

- `internal/boardengine/board.go`: the `mergeResult` comment is now two sentences, one per line.
- `internal/reportengine/digest.go`: the `slugsAfterRenamesAndMerges` comment breaks at a clause boundary, with one sentence per line.

`lym gate test --gate darn-write` passed: tier1 1363 passed, tier0 guard 167 passed. The fix is committed and the worktree is clean.
