# Card 10 — dobby-cut

**Custom:**
- `internal/dobbyengine/accountrename_test.go`
- `internal/dobbyengine/archivetagexpiry_test.go`
- `internal/dobbyengine/autonomycells_test.go`
- `internal/dobbyengine/autonomyfold_test.go`
- `internal/dobbyengine/boltsquash_test.go`
- `internal/dobbyengine/cachetrim_test.go`
- `internal/dobbyengine/catchup_test.go`
- `internal/dobbyengine/config_test.go`
- `internal/dobbyengine/describe_test.go`
- `internal/dobbyengine/donerun_test.go`
- `internal/dobbyengine/events_test.go`
- `internal/dobbyengine/foreignwaits_test.go`
- `internal/dobbyengine/gatehold_test.go`
- `internal/dobbyengine/handover_test.go`
- `internal/dobbyengine/intake_test.go`
- `internal/dobbyengine/knockoff_chaseid_test.go`
- `internal/dobbyengine/knockoff_test.go`
- `internal/dobbyengine/land_test.go`
- `internal/dobbyengine/landnotice_creel_test.go`
- `internal/dobbyengine/landnotice_test.go`
- `internal/dobbyengine/launcher_test.go`
- `internal/dobbyengine/leftover_test.go`
- `internal/dobbyengine/logfile_test.go`
- `internal/dobbyengine/logins_test.go`
- `internal/dobbyengine/loop_catchup_test.go`
- `internal/dobbyengine/loop_move_test.go`
- `internal/dobbyengine/loop_test.go`
- `internal/dobbyengine/loop_worktreegone_test.go`
- `internal/dobbyengine/owned_test.go`
- `internal/dobbyengine/parked_test.go`
- `internal/dobbyengine/passes_test.go`
- `internal/dobbyengine/pauselift_test.go`
- `internal/dobbyengine/piecer_test.go`
- `internal/dobbyengine/pushsummary_test.go`
- `internal/dobbyengine/recur_test.go`
- `internal/dobbyengine/reflect_test.go`
- `internal/dobbyengine/reinterpret_test.go`
- `internal/dobbyengine/reportflush_test.go`
- `internal/dobbyengine/rig_test.go`
- `internal/dobbyengine/runnotice_test.go`
- `internal/dobbyengine/runstall_test.go`
- `internal/dobbyengine/runwatch_test.go`
- `internal/dobbyengine/seam_enforcement_test.go`
- `internal/dobbyengine/start_test.go`
- `internal/dobbyengine/starts_test.go`
- `internal/dobbyengine/state_test.go`
- `internal/dobbyengine/tasksetting_test.go`
- `internal/dobbyengine/tenterbudget_test.go`
- `internal/dobbyengine/tenterpolicy_test.go`
- `internal/dobbyengine/tidy_test.go`
- `internal/dobbyengine/triageagent_test.go`
- `internal/dobbyengine/triagesetting_test.go`
- `internal/dobbyengine/view_test.go`
- `internal/dobbyengine/waitreminder_test.go`
- `pattern/PATTERN-bolt-squash.md`
- `pattern/PATTERN-owner-machine.md`
- `pattern/PATTERN-tent-exits.md`

**After:**
- `1-dobby-chase-rules`
- `2-dobby-stall-rules`
- `3-dobby-start-rules`
- `4-dobby-cadence-rules`
- `5-dobby-intake-triage-rules`
- `6-dobby-lock-wait`
- `8-dobby-pass-flows`
- `9-dobby-loop-daily-flows`

**Intent:**
Delete `internal/dobbyengine`'s narrow tests that a row of cards 1 to 6 or a flow of cards 8 and 9 covers, working from the redundancy report, per the decision record's added entries: one card for the package, never one per test.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/dobbyengine -out .scratch/test-redundancy-test-cut-dobby-batten.md`, the command the decision record's added entry names, with `tier2` added to the tags only if the package holds a `tier2` test.
   The report file is not committed.
   Its evidence is the stderr line `redundancy: <pkg> (<n> tests)` and the package section's candidate list, which the commit message names.
2. Delete each top-level test the report lists as removable whose rule a kept row or flow holds, and name in the commit message, per deleted test, the row, flow or lower-package test that covers it, or the D6 clause that lets it go.
   A test the report lists under no coverage stays, unless a D6 clause other than the first lets it go;
   a past case that guards something critical stays as a row or a flow step, never as its own test.
   The report judges top-level tests only, so a subtest goes only where a card of this plan names it with the row or flow step that holds it, as card 9 does.
3. Delete each harness, fake, fixture or helper that no test uses after the deletions (D8), fold the per-file harness types still used into `newRig` options so no file but `rig_test.go`, `export_test.go` and `knockoff_relay_test.go` declares a harness or fake type (D2), and delete a test file the cut empties.
4. Keep a `//testtiming:keep` marker only on a surviving test whose reason still holds (D6).
5. Run the same command again; its report is the proof that no deleted test was the only holder of a rule.

The guard `TestToldGeometryInvariant_AllowlistOnly` in `seam_enforcement_test.go` keeps its assertions and is never deleted (D7); the file is listed so its other tests, if any, are judged by D6 as D7 asks.
`testmain_test.go`, `export_test.go`, `stallchain_test.go` and `knockoff_relay_test.go` are not in this card's list.
A kept test that reaches a refusal asserts its message, way forward included (`PATTERN-refusal-way-forward`).

Three background files cite tests of this package: `pattern/PATTERN-bolt-squash.md` cites `TestSquashBoardDaily`, `pattern/PATTERN-owner-machine.md` cites `TestCatchUp` and `TestRun_CatchUp`, and `pattern/PATTERN-tent-exits.md` cites `TestAlertTenterBudgets`.
Each citation of a test this plan deletes from the package is pointed at the row or flow that now holds its rule; no PATTERN entry line changes.
A `grep -rn` for each deleted test name over `pattern/` and over the package's `.go` files proves the list complete:
each hit outside the deleted test's own doc comment is pointed at the row or flow that now holds the rule.

The card is `Custom` because the tests it deletes are the ones the report names when it runs, so no target list can name them ahead; the list above is every test file of the package the report can name, plus the backgrounds that cite them.
The cut only removes tests and moves helpers, so it shortens the package's `tier0` run.
