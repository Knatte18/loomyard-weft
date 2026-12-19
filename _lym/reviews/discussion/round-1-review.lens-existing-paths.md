```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced every existing code path that writes, resets or reads the state each decision touches.

**Paths traced, per decision**

- **D2, peer stay-here subtests going under D5.** The path is `farmBar` → `peerCause` (`internal/gatecli/farmroute.go:222-223`, `internal/gatecli/farmpeer.go:113`), which turns `farmcore`'s choice into the stay cause. It **survives**: the rows of `TestFarmBar` hold `PeerNoneApproved` and `PeerSSHUnmatched` (`internal/gatecli/farmroute_test.go:134-137`), and `TestFarmPair` still asserts "approves no peer of" (`internal/gatecli/pair_integration_linux_test.go:316`).
- **D2, farm fallback moved to a pure helper.** The paths are `runFarm` → `farmRerunCause`, and `checkBudget` → `rerunOnFarm` → `rerunOnLocalSlots` (`internal/gatecli/farmroute.go:438-520`, `591-655`). These **break the record's premise**, but that point is walkthrough's and bound-breaker's, not this lens's.
- **D2 and D4, new tables, against the test-count ratchet** (commit `ee8554667`; PATTERN-test-speed "A package holds to its test count"). This **breaks**: see finding 2.
- **D3, farm helpers moving into `farmrun_integration_linux_test.go`.** No test file outside the Linux files calls a helper declared in `farm_integration_linux_test.go`, so the non-Linux build **survives**.
- **D4, `//lym:only` keys.** `withOnlyTests` and `gatecore.PartitionOnlyTests` read the marker of each top-level test. This **survives** under D4's exact-keys rule, including the `upkeep` .NET red-first run beside the unmarked runs of the other languages.
- **D5 and D6, `//testtiming:keep` and `docs/benchmarks/test-redundancy.md`.** Only `cmd/testtiming/redundancy.go` reads the report (it splices into it). The run writes to `.scratch/`, and the committed report goes stale only as a measurement report. **Survives.**
- **D7, `package_costs` `latest` under `--slug`.** `runReport` filters records by slug before it folds `latest`, and sets `Measured` to `record.Start` (`internal/gatecli/report.go`, lines 255-331 of the file). A `latest` read from `--slug` therefore holds only this run's records, and the same-second check against `tier_runs.start` holds by construction. The check is valid, though trivial. **Survives**, as long as the figures are read before any later tier1 call of this slug that measures `gatecli`.
- **D7 and D1, the merge base against a parent merge.** This **breaks**: see finding 1.
- **D8, text that names tests.** The `pattern/*.md` backgrounds name `internal/gatecli` tests only generically (`pattern/PATTERN-gate-farm.md:43`), and `docs/overview.md` names no test. **Survives.**

**Findings**

1. **MEDIUM, class `design`.** Location: `_lym/discussion/decision-record.md`, D7 and the D1 acceptance criterion.
   - Summary: the before figures are pinned to "the merge base", read once before the first card. A merge of the parent branch moves the merge base and adds the parent's tests. The PATTERN tells a cost finding's way forward to merge the parent branch, and `farm-keep-runs-on-septim` adds a tier1 farm-kit test and a tier0 row to `internal/gatecli`. After such a merge, the "after" figures and the test-count ratchet's baseline both rest on a new base, while the "before" figure stays the old call's.
   - Consequence: the D1 criterion ("no more test lines or top-level tests than at the merge base") and the D7 criterion ("tier1 processes after are not above its before figure") have no defined base. A parent landing in `gatecli` can fail the D7 criterion or mask the cut.
   - Fix: say which base the figures use when the run merges its parent, and re-measure "before" on the new base (or state the parent's delta).
   - Evidence: `pattern/PATTERN-test-speed.md:394-396` and `421-422`; the `farm-keep-runs-on-septim` board entry's done-when.
2. **MEDIUM, class `design`.** Location: `_lym/discussion/decision-record.md`, D2's third bullet (a new `gatecli` farm table) and D4's tables, together with D6's single deletion card per package.
   - Summary: the test-count ratchet fails any task call whose package count rises past the merge base's. A new top-level `tier0` farm-fallback table test in `gatecli` (and any new fold target added before its narrow tests go) raises the count at that card's gate. D6 puts the deletions in one later card per package, and D2 asks for a baseline raise only for `gatecore`.
   - Consequence: the move card's gate fails, unless the same card deletes what the new test replaces or states a raise. The record names neither.
   - Fix: require each card that adds a top-level test, or the farm table, to delete in the same card the tests it covers, so the count never rises. Otherwise extend D2's baseline-raise clause to `internal/gatecli`. Alternatively, put the farm rows in the existing `TestFarmRerunCause` and `TestFailOnCarriedToolSkips` tables.
   - Evidence: `pattern/PATTERN-test-speed.md:416-429`; `internal/gatecli/farmroute_test.go:228` and `287` (the existing tables).

**Tool calls**

1. `internal/gatecli/report.go` lines 248-345: how `latest` is chosen and whether `--slug` filters it. My context had only the report's output.
2. `farmpeer.go` functions and the peer-cause strings in tests: whether `gatecli`'s rendering of the peer choice stays tested once the subtests go.
3. Readers of `test-redundancy.md`, and `//testtiming:keep`, `//lym:guard` and `//lym:watch` markers in both packages: who reads the state D5 and D6 change.
4. Non-Linux test files calling helpers of `farm_integration_linux_test.go`: whether D3's move breaks the non-Linux build.
5. Other tests of `peerCause`'s outputs, and `TestFarmBar`'s peer rows: to confirm the result of call 2.

I created no throwaway repository.
