# Card 17 — batten-cut

**Custom:**
- `internal/battencli/arm_runverdict_test.go`
- `internal/battencli/arm_seed_test.go`
- `internal/battencli/awaiting_test.go`
- `internal/battencli/beamflow_integration_test.go`
- `internal/battencli/beamfork_test.go`
- `internal/battencli/beamland_test.go`
- `internal/battencli/bootstrapverb_test.go`
- `internal/battencli/cancel_test.go`
- `internal/battencli/cancelcmd_test.go`
- `internal/battencli/cancelflow_integration_test.go`
- `internal/battencli/cancelmarker_test.go`
- `internal/battencli/catchup_test.go`
- `internal/battencli/catchupflow_integration_test.go`
- `internal/battencli/childdriverkind_test.go`
- `internal/battencli/childrecipe_test.go`
- `internal/battencli/cleanup_helper_test.go`
- `internal/battencli/cleanup_test.go`
- `internal/battencli/cli_helper_test.go`
- `internal/battencli/cli_test.go`
- `internal/battencli/codetipsettle_test.go`
- `internal/battencli/commanddeps_test.go`
- `internal/battencli/commitstatus_test.go`
- `internal/battencli/continue_pass_test.go`
- `internal/battencli/createflow_integration_test.go`
- `internal/battencli/dobbyflow_integration_test.go`
- `internal/battencli/dobbynotice_test.go`
- `internal/battencli/dobbyreading_test.go`
- `internal/battencli/driverdeps_test.go`
- `internal/battencli/flowrig_integration_test.go`
- `internal/battencli/gostatement_enforcement_test.go`
- `internal/battencli/goto_test.go`
- `internal/battencli/hubslots_test.go`
- `internal/battencli/inprocess_test.go`
- `internal/battencli/land_test.go`
- `internal/battencli/landpull_integration_test.go`
- `internal/battencli/lock_test.go`
- `internal/battencli/overview_test.go`
- `internal/battencli/overviewaccounts_test.go`
- `internal/battencli/overviewdobby_test.go`
- `internal/battencli/overviewweave_test.go`
- `internal/battencli/owner_helper_test.go`
- `internal/battencli/owner_readopt_test.go`
- `internal/battencli/owner_test.go`
- `internal/battencli/pairflow_integration_test.go`
- `internal/battencli/parentlock_test.go`
- `internal/battencli/passgate_integration_test.go`
- `internal/battencli/paths_test.go`
- `internal/battencli/pausehold_test.go`
- `internal/battencli/predrive_test.go`
- `internal/battencli/readoptflow_integration_test.go`
- `internal/battencli/refusal_test.go`
- `internal/battencli/reopen_window_test.go`
- `internal/battencli/review_test.go`
- `internal/battencli/rig_test.go`
- `internal/battencli/run_test.go`
- `internal/battencli/runsettings_test.go`
- `internal/battencli/runshedflow_integration_test.go`
- `internal/battencli/runviewstatus_test.go`
- `internal/battencli/specfill_test.go`
- `internal/battencli/startguard_test.go`
- `internal/battencli/step_test.go`
- `internal/battencli/teardownflow_integration_test.go`
- `internal/battencli/wire_seams_test.go`
- `internal/battencli/wire_test.go`
- `internal/battencli/wiring_test.go`
- `pattern/PATTERN-pair-remote.md`
- `pattern/PATTERN-run-fsm.md`

**After:**
- `11-batten-beam-catchup-rules`
- `12-batten-dobby-read-rules`
- `13-batten-arm-rules`
- `14-batten-tier0-rig-wiring`
- `15-batten-flowrig-outliers`
- `16-batten-flow-cut`

**Intent:**
Delete `internal/battencli`'s narrow tests that a row of cards 11 to 13, the wiring test of card 14 or a kept flow covers, working from the redundancy report, per the decision record's added entries: one card for the package, never one per test.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/battencli -out .scratch/test-redundancy-test-cut-dobby-batten.md`, the command the decision record's added entry names, with `tier2` added to the tags only if the package holds a `tier2` test.
   The report file is not committed.
   Its evidence is the stderr line `redundancy: <pkg> (<n> tests)` and the package section's candidate list, which the commit message names.
2. Delete each top-level test the report lists as removable whose rule a kept row or flow holds, and name in the commit message, per deleted test, the row, flow or lower-package test that covers it, or the D6 clause that lets it go.
   A test the report lists under no coverage stays unless a D6 clause other than the first lets it go;
   a past case that guards something critical stays as a row or a flow step.
   The report judges top-level tests only, so a subtest goes only where a card of this plan names it with what holds it, as card 16 does.
3. Delete each fake, fixture or helper no test uses after the deletions (D8), a `copyHub` included when none is left, and delete a test file the cut empties.
   D3 keeps as `tier0` tests only pure table tests, the D7 guards and one wiring test, and D2 has `rig_test.go` hold the receiver fake and beside it only what those tests need.
   For each wired `tier0` test the report names as a rule's only holder, move its case into `TestBattenCLI_ActsOnEachMovedRule` or a table row, then delete the test, so none stays as a departure from D3.
   After the deletions, move every harness, fake and recorder type a surviving test declares elsewhere, with its methods and constructors:
   into `rig_test.go` when a `tier0` test uses it (`rig_test.go` carries no build tag, so the `tier1` flows reach it there too), else into `flowrig_integration_test.go`.
   `fakeOwners`, `catchUpPushFixture`, `accountResolutionRecorder`, `madeRecorder` and `failedStopRecorder` are examples that kept flows use today.
   Afterwards no other `_test.go` file of the package but `testmain_integration_test.go` declares one (D2's criterion, `pairPushCounter` and the other TestMain seam types staying).
   The wiring test's catch-up cases cover the unreachable-origin, registration and other-failure `catch_up_` rows of `TestRunCmd_ResumeDispositions`, and its `HubSlots` case covers `TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone`.
4. Keep a `//testtiming:keep` marker only on a surviving test whose reason still holds (D6).
5. Run the same command again; its report is the proof that no deleted test was the only holder of a rule.

The D7 guards `TestNoBareGoStatement` (`gostatement_enforcement_test.go`), `TestWire_EverySeamFilled` (`wire_seams_test.go`) and `TestBattenDriverDeps` (`driverdeps_test.go`) keep their assertions and are never deleted;
their files are listed so their other tests are judged by D6, as D7 asks.
`deploy_integration_test.go` and `testmain_integration_test.go` stay out of the list.
A kept test that reaches a refusal asserts its message, way forward included (`PATTERN-refusal-way-forward`).

Two background files cite tests of this package: `pattern/PATTERN-pair-remote.md` cites `TestBattenRun_RefusesWhatItMustThenCreatesSeedsRunsLandsAndTearsDownATask`, and `pattern/PATTERN-run-fsm.md` cites `TestNewCommitStatusSeam` and `TestSettleCodeTip`.
Each citation of a test this plan deletes from the package is pointed at the row or flow that now holds its rule; no PATTERN entry line changes.
A `grep -rn` for each deleted test name over `pattern/` and over the package's `.go` files proves the list complete:
each hit outside the deleted test's own doc comment is pointed at the row or flow that now holds the rule.

After this card, the session runs one `tier1` gate call naming `./internal/battencli` and no test filter, so the package's `tier1` row in `lym gate report --slug test-cut-dobby-batten` covers every test for D10.

The card is `Custom` because the tests it deletes are the ones the report names when it runs; the list above is every test file of the package the report can name, plus the backgrounds that cite them.
The cut only removes tests and helpers, so it shortens the package's `tier0` and `tier1` runs.
