Fixed `TestEnsure_StaleWalk` (`internal/hubreconcile/ensure_integration_test.go`):
the expected string `solidDarnFollowed` lacked a space (`3,reviewer_model`).
The verify log shows the reconcile writes `3, reviewer_model`, so the intended assertion is unchanged.
The fix is committed.

`lym gate test --gate darn-write` afterwards: tier1 2181 passed, 0 failed, 4 skipped; tier0 vet and guard passed; tier5 ran no test.

Nothing left unfixed.
