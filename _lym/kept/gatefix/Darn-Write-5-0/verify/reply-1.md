Fixed both findings in `internal/boardengine/ownerset.go`: the comment above `ErrClaimPushRefused` and the `SetOwners` doc line about a claim's deferred push each reached 120 characters. Each is now split at a clause boundary, with no wording change.

`lym gate test --gate darn-write` then passed: tier1 ran 1595 tests with none failed, and the tier0 guard ran 168 with none failed.

I left nothing unfixed. The fix is committed, and the worktree is clean.
