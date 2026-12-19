# Card 3 — loomcli-driver-bootstrap-fold

**Edit:**
- `internal/loomcli#`
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Fold `internal/loomcli`'s `tier0` tests of the driver start and the bootstrap into table tests (D4, D5), test files only.
The family's files are `start_driver_test.go`, `start_midmerge_test.go`, `start_watchdog_test.go`, `bootstrap_test.go`, `bootstrapverb_test.go`, `sharedbootstrap_test.go`, `arm_seed_test.go`, `looparm_test.go`,
`driverlaunch_test.go`, `driverprompt_test.go`, `driverreport_test.go`, `driverresume_test.go`, `driverresumeline_test.go`, `driverspec_test.go`, `resume_test.go`, `gotoresume_test.go`, `gotoentry_test.go`, `step_test.go`, `looplock_test.go`, `parkwait_test.go` and `pausehold_test.go`.
The `tier2` files of this family stay as they are (D4).

The fold, judged per verb:
- Tests of one start, arm, resume or bootstrap behaviour become rows of one table test of it, over the rig's receivers.
- `step_test.go`'s table of `stepKindForBootstrapStage` stays the home of the bootstrap kind mapping (D2).
- The resume refusal's words are `loomcore.NoLiveDriverRefusal`'s, with rows in `internal/loomcore/driverstrand_test.go`, so a `loomcli` test asserting those words is deleted (D2);
  the build stamp and reed-state checks of the resume flow stay.
- The rules of D5 hold as for every fold: a `loomcore`-decided rule, a wording pin and a single past finding with no kept break go.
- These files are named elsewhere and stay files with the tests named there:
  `bootstrap_test.go` (`internal/loomcli/doc.go`), and `driverlaunch_test.go` and `driverspec_test.go` (`tools/sandbox/SANDBOX-CORE-SUITE.md`).
- A `//testtiming:keep` marker goes with its test, or its reason moves onto the table that holds its case.

A `## loomcli` row of `docs/research/no-fake-other-modules/loom-landing.md` that names a helper or file this card removes or moves names what replaced it, its verdict kept (D8).
Every removed test gets its ledger line in the `loomcli` section.
Estimate: 0 seconds added to one `tier0` run, since the tables run the calls of the tests they replace.

**ImpactSummary:** Test-only change inside loomcli's driver and bootstrap test files; production code, other packages and the tier2 smoke flows are untouched.
