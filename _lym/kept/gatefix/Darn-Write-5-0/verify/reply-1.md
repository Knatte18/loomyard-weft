Fixed both listed failures, one stale expectation in `TestGoDriver_HaltIdentityAndStores`
(`internal/sheddriver/stopidentity_test.go`, the case where a dead driver persisted a stop with the record closed).
The case expected a row's third halt to be the operator's, in the hand-back notice and in the recorded facts.
It now expects the orch, as decision A of the decision record and commit `a5f2f96b2` have it.
The `wantVerdict` field had no other user and is removed, so every case asserts `orch`.

Left unfixed: none.

`lym gate test ./internal/sheddriver` and `lym gate test --gate darn-write` both pass.
