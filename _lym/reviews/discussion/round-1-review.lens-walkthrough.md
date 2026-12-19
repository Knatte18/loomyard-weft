```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case, using the data each step actually gets.

**Walkthrough list**
- D1, the whole cut judged per package (`sheddriver`): purpose met.
- D2, Bouncer `settleUndecided` / `softCapRule` / `escalateRecording` moved to fact struct in, decision out: purpose ("no change of behaviour") not met. See F1.
- D2, `sheddriver` with every `TestGoDriver_Settle` case turned into a `decideDrive` row, a no-group row included: purpose ("each rule tested") not met. See F2.
- D3, `shedengine` helpers folded into `testsupport_test.go`: purpose met.
- D4, `shedengine` tier1 with three kept takeover tests and two folded rows: held. The three named tests all sit in `takeoverrun_integration_test.go`.
- D5, the delete list run against the `TestGoDriver_Settle` no-group rows: these rows fall under no D2 row and no D4 flow. D2 still turns them into rows (F2).
- D6/D7, `shedrecipe` after-figures once its two tier1 files move to tier0 as D6 asks: purpose not met. See F3.
- D7, before-figures through `--slug test-cut-shed`: held for the before call. The fallback produces nothing (F4).
- D8, a comment naming a removed helper: purpose met.

**Findings**

F1 — MEDIUM, design
- Location: decision-record.md D2 (the bound and the `shedadapters` family), and the "Review: D2 — no change of behaviour" criterion.
- Summary: in the Bouncer, reads are lazy, conditional and interleaved with effects. Filling a fact struct up front changes which reads run, what fails and in what order, and D2 states nothing that bounds this.
- Walkthrough, `settleUndecided`:
  - `blockingEscalationDetail` reads the ledger only when the window is open and `BlockingEscalates` is set.
  - `cfg.LiveRed` is called only on the auto-accept branch.
  - `recordAutoAccept` writes before `acceptRound`.
  - `softCapRule` reads round−1's decision and ledger only when `round >= 2`, a design-wrong key is open, the round is not at hard cap and the verdict is not circling. An unreadable previous ledger escalates only on that path.
  - `escalateRecording` calls the `OnHalt` effect, a sandbox reap, before `state()` reads `LiveRed`.
- If the facts are read up front, `LiveRed` and the previous ledger are read on every call, and `LiveRed` is read before `OnHalt` instead of after it. A read error on a branch that is never taken today becomes an input to the decision.
- Evidence: `internal/shedadapters/bouncer.go:1426-1468`, `1489-1541`, `1552-1572`, `1600-1612`, `1662-1697`.
- `sheddriver` already fills its facts with conditional reads that return errors (`internal/sheddriver/drive.go:756-820`). The record names neither this pattern nor a lazy-fact form, so the "no change of behaviour" review has nothing to check against.

F2 — MEDIUM, design
- Location: decision-record.md D2, `sheddriver` bullet; D4 `sheddriver` flow.
- Summary: "each `TestGoDriver_Settle` case becomes a row" of `decideDrive` cannot hold the cases whose rule is outside `decideDrive`. The nil-seam-group rule of `PATTERN-shed-driver` loses its only test.
- Walkthrough:
  - `TestGoDriver_Settle` asserts, per row, the order of seam calls, the settle records appended and what a hand-back leaves on disk. Its no-group rows leave an optional group nil (`internal/sheddriver/drive_test.go:67-68, 263`).
  - `decideDrive` returns only an action, wait, friction note and board sync (`driverules_test.go:183-195`).
  - The nil-Arbiter branches are decided in `drive.go:596`, `drive.go:693` and `arbitrate.go:126`, not in `decideDrive`. Only `BoardSync` reaches the facts (`drive.go:790`).
  - D4's one `sheddriver` loop flow (re-step, tackler, arbiter, hand-back) has no nil-group case.
- The pattern's rule ("A nil group or closure, `Wait` excepted, only removes rows… No unwired seam adds a resume path", `pattern/PATTERN-shed-driver.md:45-49`) and the effect assertions on settle records end up in no row and no flow.

F3 — MEDIUM, design
- Location: decision-record.md D6 and D7, with their acceptance criteria.
- Summary: a package whose tier1 tests all move to tier0, as D6 asks, gets no after-figure from a tier1 call. D6's "at most its before figures" then cannot be decided.
- Walkthrough:
  - `shedrecipe`'s only tier1 tests are `entries_describe_integration_test.go` and `entries_harden_integration_test.go`. D4 gives `shedrecipe` tier0 flows only, and D6 moves any tier1 rule a row can hold.
  - With them gone, tier1's `{test_targets}` leaves the package out, since it lists only packages that hold a test of the tier (`PATTERN-test-speed.md:43-46`).
  - Tier1 covers tier0, and tier0 sets `test_cache: true` (`_bolt/_lym/config/gate.yaml:13, 26`). The package's tier0 tests can then be answered from the cache, which records no cost (`internal/gatecli/tierrun.go:327-338`, `counters.go:336`).
  - The result is no tier1 `package_costs` row for `shedrecipe` (`report.go:328-331`). D7's fallback covers only the before call.
- The same holds for any package whose tier1 tests all fold to tier0.

F4 — LOW, consistency
- Location: decision-record.md D7, fallback sentence.
- Summary: under `--slug test-cut-shed`, "states its newest `tier1` row instead" finds no row. Today the slug has no tier1 `latest` for any of the six packages; only tier2 baselines appear. The hub-wide newest row needs the unfiltered report, which D7 does not name.
- Evidence: the `lym gate report --slug test-cut-shed` output in context shows `latest: null` for all six; filtering is at `report.go:328-331`.

**Tool calls**
1. `internal/gatecli/tierrun.go:318-346` and a config attempt: which tiers keep the `go test` cache. Context lacked the tier cache rule.
2. `lym config show gate` grep: tier1 settings. It returned nothing useful.
3. `internal/gateslot/doc.go:210-225` and a search for gate yaml files: the meaning of `test_cache` and where the hub config lives.
4. `_bolt/_lym/config/gate.yaml:1-40`: tier0's `test_cache` and tier1's `covers` and `LYM_TEST_TIER`. Context lacked the hub's tier config.
5. Grep of `drive.go` for how facts are filled and nil-seam branches: whether the no-group rule lives in `decideDrive`. Context lacked the fact-filling code.

No throwaway repositories created.
