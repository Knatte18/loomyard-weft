```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries. The goal points come from the board entry's `## Idea`:
- **I1:** give each tier its own `go test` arguments, so tiers stop overwriting each other's cache entry.
- **I2a:** let a tier opt out of `-count=1` in its config.
- **I2b:** turn the opt-out on for tier0 first.
- **I3:** measure the cache's growth over some days before keeping it, beside the one-day trim `lym cleanup` already has.

**Changes, and the decision each traces to:**
- **C1, the `test_cache` key** (`internal/gateslot/tiers.go`: the `Tier.TestCache` field, `tierFile.TestCache`, the `decodeTier` mapping, and the refusal for a counter that is not go-json). Traces to I2a. The refusal is part of that key's contract.
- **C2, the per-tier flag** (`internal/gateslot/pool.go`: `TierCacheKeyFlag` and `TierEnv`; `internal/gatecli/tierrun.go:235` now calls `TierEnv`). Traces to I1 and I2a. Only tiers with the key get the distinct `-skip=^tier&lt;N&gt;$`. A tier under `-count=1` writes no cache entry, so it has nothing to collide with, and I1's purpose holds.
- **C3, the `withLeadingGoFlag` extraction** (`pool.go`: `WithTestCacheOff` now delegates to it). Forced by C2, because two exported functions now share it.
- **C4, docs and comments** (`internal/gatecli/doc.go` test-cache section, the `runTierCommands` doc comment, `internal/gateslot/doc.go` lines 49-50 and 100, the `TestCacheOffFlag` comment, the `template.yaml` key list). Forced by C1 and C2, whose changes made these texts stale.
- **C5, tests** (`config_test.go` rows that load and refuse the key, `pool_test.go` `TierEnv` rows). Forced by C1 and C2.

No change traces to nothing.

**Decisions, and the changes that build each:**
- **I1:** built by C2.
- **I2a:** built by C1 and C2.
- **I2b:** no change builds it. The template seeds `tiers: {}` (`internal/gateslot/template.yaml:15`), and the hub's `gate.yaml` lives in the board directory, which the code repo does not track. The committed diff therefore cannot turn the key on for tier0; that is a hub config write, and the change description says so. Not a finding.
- **I3:** no change builds it. The measurement is operational work over days and cannot be code in this diff; the change description defers it to after landing. Not a finding.

**Findings:** none.

Tool calls:
1. Grepped `internal/gateslot/template.yaml` for tier seeds and `git ls-files` for a tracked `gate.yaml`. My context lacked whether this repo's diff could carry I2b's tier0 setting.
