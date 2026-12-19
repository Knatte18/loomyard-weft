# Card 4 — loomcli-wiring-fold

**Edit:**
- `internal/loomcli#`
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Fold `internal/loomcli`'s `tier0` wiring tests into table tests (D4, D5), test files only.
The family's files are `wiring_test.go`, `wiring_beam_test.go`, `wiring_commitstatus_test.go`, `wiring_darn_test.go`, `wiring_seams_test.go`,
`aheadwiring_test.go`, `driftwiring_test.go`, `drivewiring_test.go`, `gotowiring_test.go`, `hardenwiring_test.go`, `parentseatwiring_test.go`, `pawlwiring_test.go`, `raddlewiring_test.go` and `samplerwiring_test.go`.
The `tier1` `wiringfamily_*` files are no part of this card.

The fold, judged per seam:
- Tests of one wiring member over cases of one behaviour become rows of one table test of it.
- `aheadwiring.go`'s reads decide through `loomcore.StuckCount`, `LandingsOf`, `StandDependencies`, `PlannedCandidate` and `RetriesDeferredWrite` (D2),
  so a test asserting one of those choices rather than the wiring that feeds them is deleted.
- The rules of D5 hold as for every fold.
- A `//testtiming:keep` marker, such as the one at `driftwiring_test.go:69`, goes with its test, or its reason moves onto the table that holds its case.

A `## loomcli` row of `docs/research/no-fake-other-modules/loom-landing.md` that names a helper or file this card removes or moves names what replaced it, its verdict kept (D8).
Every removed test gets its ledger line in the `loomcli` section.
Estimate: 0 seconds added to one `tier0` run.

**ImpactSummary:** Test-only change inside loomcli's tier0 wiring test files; production code, other packages and the tier1 family flows are untouched.
