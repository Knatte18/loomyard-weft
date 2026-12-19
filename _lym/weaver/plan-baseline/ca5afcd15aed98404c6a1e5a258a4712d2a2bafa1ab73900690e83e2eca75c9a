# Card 9 — loomcli-deletion

**Edit:**
- `internal/loomcli#`
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `cmd/lym#allowedLongSleepers`

**Intent:** Delete `internal/loomcli`'s narrow tests that a kept row or flow already covers, from the redundancy report's candidate list, and lower `builderCallCap` (D4, D5, and the record's added entries on report-driven deletion).

The evidence is this one command, run from the worktree root after the package's fold cards:
`go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/loomcli -out .scratch/test-redundancy-test-cut-loom-plan.md`.
`tier2` is in the tags because the package holds `tier2` tests; their four flows stay as they are (D4).
Before the run, remove a report an earlier run left, `rm -f .scratch/test-redundancy-test-cut-loom-plan.md`, since a run whose tags differ from the file's header refuses.
The file is not committed.
Its stderr line `redundancy: ./internal/loomcli (<n> tests)` and the report's candidate list are the evidence; the list is evidence, never a verdict (D5, `PATTERN-test-speed`).

A listed candidate is deleted only after a hand check that a kept row or flow asserts what it asserts;
candidates are deleted together only when they are all in the report's removable set;
a candidate whose assertions differ from every kept test is kept, or folded as a row into the test that holds its behaviour.
The tests D5 keeps stay under their names: `builderbudget_test.go`'s test and `fixtureprocesses_integration_linux_test.go`'s, whose seeded self-tests may fold into one table per guard.
So do the files and tests other text names, as the fold cards list them: `bootstrap_test.go`, `landingdeps_test.go`, `validateprogress_test.go` (keyed by `allowedLongSleepers`), `cli_test.go`'s tests named by `internal/burlercli` and `internal/webstercli`, `parity_test.go` with its `TestGateParity_*`, `stencilpins_test.go`, `driverlaunch_test.go`, `driverspec_test.go` and `smoke_driverstrand_test.go`.
A test this card deletes that some text outside dated reports names has that text updated in the same commit, found by `grep -rn` for its name over the tree outside `docs/research` dated reports and `docs/benchmarks` (D8);
a `docs/research/no-fake-other-modules/` row naming a removed helper names its replacement, its verdict kept.
Every helper, wrapper and export-for-test that nothing reads after the deletion goes (D5).
Each deleted test gets its ledger line in the `loomcli` section, naming the kept row or flow that holds its rule, or naming it a wording pin, a lower package's own answer, or a past finding with no kept break.

Last, after the run's last merge of its parent branch so far, count the fixture builder call sites `scankit.RequireFixtureBuilderCap` counts in `internal/loomcli`,
and set `builderCallCap` in `builderbudget_test.go` to that count, so `TestLoomcliTests_StayWithinTheBuilderCallCap` fails on one more.
A site a parent landing added is counted in; card 33 recounts it after the parent merges that land later.

The card removes tests and adds none; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Removes loomcli tests the report and a hand check show redundant and lowers the builder cap; production code and other packages are untouched, and the texts naming a removed test follow it.
