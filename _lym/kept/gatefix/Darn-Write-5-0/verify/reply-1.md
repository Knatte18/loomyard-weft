Fixed `TestRecordSeedDeps_ReadsTheRunsSeed` in `internal/loomcli/wiring_test.go`.

The test expected `Recipe: "tapestry"`, but `recordSeedDeps` in `internal/loomcli/wiring.go` returns `shedrun.RecipeMotif` on purpose.
That change came from commit ee371508e, and the decision record says an arras task with no stored record runs under `motif`.
The test was stale, so I changed its expected value to `"motif"` and loosened no assertion.

`lym gate test --gate darn-write ./internal/loomcli` passed afterwards: 2270 passed, 0 failed, 4 skipped.
That run was scoped to `./internal/loomcli`, not the whole repository.
I did not run `lym loom lint-comments`, since the edit touches no comment.

Nothing was left unfixed.
