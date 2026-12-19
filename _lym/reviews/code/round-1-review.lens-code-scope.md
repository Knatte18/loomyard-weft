```yaml
lens: code-scope
outcome: reported
```

Task: review the diff under the code-scope lens, tracing each change to the goal points of the board entry and each goal point to the changes that build it.

**Decisions.** The answer key is a decision record alone, with no `Added after Discussion` entries. The decision record is `_lym/discussion/decision-record.md`:
- **G1:** `lym gate report` lists the slowest tests per tier, with package, seconds and host, read from go-json output, taking the newest whole-tree run per package.
- **G2:** `lym gate report` lists each tier run's tier, host, wall seconds and CPU seconds, so tier 1 and tier 2 read per host from the verb alone (finding 1 of bench-tier-times-neve-septim).
- **L1:** Add no measuring run. Where a record lacks a figure, record it at the tier run and say so in the change description.
- **L2:** Put the proof as rows in an existing gate report test, with no new test function.

**Changes and what they trace to:**
- **C1: record slowest tests per package.** Traces to G1, which needs per-test times the record lacked, and L1 (recorded at the tier run, stated in `summary.md`). Files: `gateslot/budgetrecord.go` (`PackageTests`), `gateslot/runlog.go` (`SlowestTests`), `gatecli/budget.go` (`wholeSlowestTests`), `gatecli/tierrun.go` (finishTierRun), `gatecli/countersdoc.go`.
- **C2: `slowest_tests` in the report.** Traces to G1. Files: `report.go` (newestTests loop, `packageTestTimes`, `slowTestRow`, `slowestTestRows`, `slowestTestsReported`, the runReport comment).
- **C3: `tier_runs` in the report.** Traces to G2. Files: `report.go` (`tierRunFigures`, `tierRunFiguresOf`, the append in runReport).
- **C4: test rows.** Traces to L2, with no new test function. Files: `report_test.go` (`wantTierRuns` and `wantSlowest` columns, new `SlowestTests` fields on existing records), `budget_integration_test.go` (assertions added inside the existing `TestGateTest_PackageBudget`).
- **C5: report help and `doc.go`.** Forced by C2 and C3. The Long help had to gain the two new lists under its byte cap. The three `doc.go` lines on records before `--gate`, `--slug`/`--since` and `fixer_findings` move statements the shortened help dropped. The reworded fixer-tally sentence is part of the same shortening.
- **C6: research docs.** Forced by C3 under PATTERN-research-preamble: a change that acts on a study updates its preamble and index entry. Files: the README index entry and the outcome in the bench-tier-times-neve-septim preamble.

**Goal points and the changes that build them:**
- G1: C1 and C2.
- G2: C3, with C6 following from it. Partial, see finding 1.
- L1: C1. CPU is not recorded where it is missing, see finding 1.
- L2: C4.

**Finding 1: CPU seconds are missing for some tier runs.**
- Severity: LOW. Class: scope.
- Location: `internal/gatecli/report.go`, `tierRunFiguresOf`.
- `cpu_seconds` only exists when the record holds `package_costs`, so many `tier_runs` rows have none. The cost ratchet writes `package_costs` only under these conditions (`ratchet.go:81` and `ratchet.go:220`):
  - the call runs inside a hub;
  - it is not a copies call or a checkout call;
  - it has no filter or cost-changing args;
  - it is not a guard step.
- Rows outside those conditions carry no CPU. Non go-json tiers carry none either.
- G2 asks for CPU seconds for each tier run. L1 says a missing figure is recorded at the tier run and named in the change description.
- `summary.md` declines rusage only on the farm-protocol ground. It names no recorded figure for the local runs that lack one.
- The whole-tree timing finding 1 asks about runs inside a hub with no filter, so its case is covered. That is why the severity is LOW.
- Evidence: `ratchet.go:81` and `:220`, `report.go` `tierRunFiguresOf`, `_lym/landing/summary.md` ("Design decisions", first bullet).

No change traces to nothing. Every decision has at least one change building it.

Outside this lens: the README and preamble outcome names the slug `gate-report-slowest-tests`, which may break the tooling-names rule. That belongs to the affected-set lens and the handler.

Tool calls:
1. `grep` for `ratchet.on` in `ratchet.go`: to learn when `package_costs` gets written, which decides when `cpu_seconds` exists. The manifest did not show the ratchet's on condition.
2. `sed -n 70,95p ratchet.go`: to read that condition in full.

No throwaway repository was created.
