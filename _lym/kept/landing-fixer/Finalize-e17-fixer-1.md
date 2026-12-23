verdict: fixed

## Parent changes

## Fixes

- b08833b2694b4459b79b66553db265cbee7bc434 fills the new `PrimeLock.Holder` seam of all three locks in `envkit.FullEnv` and lists the three paths as batten-only in loomcli's `intentionallyNil`. This fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths`, `TestNilSeams_SkipsNilLegalPaths` and `TestWire_RecipeSeams`. The tier2 gate passes on `internal/testkit/envkit`, `internal/loomcli`, `internal/battencli`, `internal/battenshed`, `internal/lock`, `internal/testkit` and `cmd/lym`.
