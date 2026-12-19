Fixed `cmd/lym.TestSpawnObservability_ProductionSpawnsAreLogged` (commit `6d09235e4`).
`cmd/testtiming/redundancy.go` now imports `internal/logger`, so its allowlist entry matched nothing; I removed the entry.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass on that commit.
No failure is left.
