The reported failure needed no code change.

- The failure was that no peer could take `tier1`: the farm listener had no connected farm. It was an environment fault, not a fault in the code.
- A re-run of `lym gate test --gate darn-write` on 2026-12-22 ran on this machine and passed: tier1 had 0 failed, and the tier0 vet and guard steps exited 0.
- One tier1 test, `TestNextestJUnitContract` in `internal/gatecli`, was skipped because `cargo` is not on PATH, so that pass is not carried.
- Nothing was edited or committed.
