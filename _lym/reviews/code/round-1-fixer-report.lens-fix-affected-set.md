```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens over the two wording fixes in `_lym/landing/summary.md`.

Unchecked findings: none. F1's set (every place a test run's GOFLAGS is built) was rerun. F2 is a single claim with no set behind it.

no findings

The new F1 wording covers every member of the set:
- **Tiers:** all four tiers in `gate.yaml` set `GOFLAGS` with `-trimpath`. The tier env is appended after the inherited env (`internal/gatecli/tierrun.go:141`, `internal/gatecli/green.go:636`).
- **Non-tier holders:** `internal/driftengine/steprun.go:134`, `internal/cardverify/runner.go:95`, `internal/planglyph/typesload.go:139` and `cmd/testtiming/resources.go:141` all go through `HolderEnv`, which keeps the inherited value and appends `-trimpath`.
- **`lease.InheritEnv`:** the use at `internal/gatecli/run.go:747` sets no `GOFLAGS`, and the tier env is applied on top of it, so it is no third case.

Tool calls:
1. Grep for test-environment construction sites (`renderTierEnv`, `InheritEnv`, `WithTestCacheOff`, `HolderEnv`, `go test`). My context only had the `HolderEnv` callers and part of `tierrun.go`.
2. Read the area around `internal/gatecli/run.go:747` and `cmd/testtiming/resources.go`. My context had neither file.
