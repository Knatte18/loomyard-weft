# Card 5 — loomcli-verbs-predicates-fold

**Edit:**
- `internal/loomcli#`
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Fold `internal/loomcli`'s remaining `tier0` tests, of its verbs and predicates, into table tests (D4, D5), test files only.
The family's files are `cli_test.go`, `commitrecords_test.go`, `entryobservation_test.go`, `formatstep_test.go`, `friction_test.go`, `landingdeps_test.go`, `landingdeps_linux_test.go`, `landingdeps_markdone_test.go`, `landingdeps_verify_test.go`,
`landingindexrow_test.go`, `localpattern_test.go`, `overlay_test.go`, `ownercheck_test.go`, `parity_test.go`, `peers_test.go`, `prepush_test.go`, `projectrecord_test.go`, `pusher_test.go`, `brokerrun_test.go`, `recipekeyed_test.go`,
`rownotice_test.go`, `runrecords_test.go`, `seedinput_test.go`, `specfill_test.go`, `status_test.go`, `stencilpins_test.go`, `subjects_test.go`, `tacklerfor_test.go`, `watchfilechanges_test.go`, `raddlehandoff_test.go` and `raddleverbs_test.go`.
`builderbudget_test.go` is a kept guard (D5) and is not folded here.

The fold, judged per verb or predicate:
- Tests of one verb or predicate over cases of one behaviour become rows of one table test of it.
- The local-landing choices are decided by `loomcore` rows in `landingreads.go`, such as `ClassifyUpstreamRead`, `StepAfterRecordCommit` and `OutcomeOfRecordPush` (D2),
  so a test asserting one of those choices rather than the seam that feeds it is deleted.
- The rules of D5 hold as for every fold.
- These files and tests are named elsewhere and stay, with the tests named there:
  `landingdeps_test.go` (`internal/loomcli/landingdeps.go`),
  `cli_test.go`'s tests that `internal/burlercli/wiring_test.go:878` and `internal/webstercli/wiring_test.go:910` name in their keep reasons,
  `parity_test.go` with its `TestGateParity_*` tests (`internal/shedcli/parity_test.go`, `internal/webstercli/verify_parity_integration_test.go`),
  and `stencilpins_test.go` with `editInstalledStencil` and `TestResumeVerb_NamesStencilsChangedSinceTheRunStarted` (D4).
- A `//testtiming:keep` marker goes with its test, or its reason moves onto the table that holds its case.

A `## loomcli` row of `docs/research/no-fake-other-modules/loom-landing.md` that names a helper or file this card removes or moves, such as `raddleVerbDeps` or the `parity_test.go` rows, names what replaced it, its verdict kept (D8).
Every removed test gets its ledger line in the `loomcli` section.
Estimate: 0 seconds added to one `tier0` run.

**ImpactSummary:** Test-only change inside loomcli's tier0 verb and predicate test files; the test files other packages name keep the tests they name, and production code is untouched.
