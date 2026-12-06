```yaml
lens: code-tests
outcome: reported
```

code-tests lens: for each critical behaviour the diff adds or moves, the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. `statusRunView` sets the view's history length, repeats, reason, pause and hold times, stop time and pause refusal from the status and coverage it is given.
   Pinned by `TestStatusRunView` (`internal/battencli/runviewstatus_test.go:504`). Its expected values are literals.
2. `dobbyRunViews` calls `statusRunView` for each run.
   Pinned by the remaining rows of `TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold`, which assert `HistoryLen`, `LastRepeats` and `Error` (`dobbyruns_integration_test.go:159`).
3. `DobbyRuns`/`DobbyRunsOf` read the pause record at `pauseRecord` and pass `record.CoverageOf(slug, now)` into each view (`dobbyreads.go:373`, `dobbyreads.go:392`).
   **None.** The removed `CoveredByAHold…` row was the only test that wrote a pause record and read it back through `DobbyRuns`. Every remaining `DobbyRuns` test passes a pause path that does not exist (`dobbyruns_integration_test.go:148`, `:304`). No other test in the package reaches `DobbyRuns` with a pause record: grep found pause-record use only in the status verb, overview and wire-seam tests.
   If a covered run read as uncovered, the dobby would treat a paused run as free, which is wrong run state.
4. `HubSlots` leaves out the asking dobby's own run, a run whose entry is done or gone, a run another machine owns, a pawl run, a done run with no driver lock, and a cancelled run with its pair kept.
   Pinned by `TestHubSlots_LeavesOutARunThatHoldsNoSlot` (`hubslots_test.go:25`), but weakly: every row expects `OtherRuns: 0`, and the table has no row in which the same temp-directory setup counts a run.
   If the setup ever stopped listing the run (`shedrun.List`, `ReadSeed`, or a parent lookup that fails), every row would still pass.
   The old tier1 rows sat in one table with counting rows over the same setup, so a setup that listed nothing would have failed there.
5. `HubSlots` counts other dobbies' runs, applies the prime's cap, and handles parked runs and a done run holding its driver lock.
   Pinned by `TestHubSlots` (`hubslots_integration_test.go`), which keeps the six counting rows.
6. `cancel b --remove` from inside the beam is refused, naming the prime.
   Pinned by the new subtest `CancelRemoveOfTheBeamFromInsideItNamesThePrime` in `TestVerbs_RunFromABeam` (`beamguard_integration_test.go:215`).
7. The catch-up's reads (layout error, run slugs, launcher) behave the same when run in parallel.
   Pinned by `TestHubCatchUpReads` (`catchup_integration_test.go:279`).
8. The hub config reconcile still runs on a hub with a stale or missing stamp, now that every other test copies a stamped hub.
   Pinned by `TestArm_StaleStampReconcilesTheHubBase` (`startguard_integration_test.go:35`) and `TestBattenIntegration_RunReconcilesTheHubBeforeAndThePairAfterCreating` (`lifecycle_integration_test.go:249`). Both still copy unstamped hubs through `hubforge.CopyHub`.

**Narrow tests a broad one could hold:** none found. The two new tier0 tests pin different units, and the catch-up reads are grouped into one test.

**Findings**

- **MEDIUM, design.** `internal/battencli/dobbyruns_integration_test.go:148`: no test still pins that `DobbyRuns` reads the pause record into its views' coverage fields.
  - The diff removed the only hub-backed row that wrote a pause record and asserted `PausedSince`, `PauseHold` and `HoldLiftedAt` through `DobbyRuns`.
  - `TestStatusRunView` is handed a coverage value directly, so it never reaches the `pauserecord.Read` call at `dobbyreads.go:373` or the coverage call at `dobbyreads.go:392`.
  - Evidence: diff part 1 lines 495–501 and 533–536; `dobbyreads.go:373`, `:392`.
  - Fix: keep one `TestDobbyRuns` row that writes a live pause entry for `subject` and asserts the view's `Covered` and `PausedSince`.
- **MEDIUM, design.** `internal/battencli/hubslots_test.go:41`: `TestHubSlots_LeavesOutARunThatHoldsNoSlot` has no row in which its setup counts a run, so all seven leave-out rows would pass even if the setup never listed the run.
  - Evidence: `hubslots_test.go:41-52` and `:78` (every row wants `{MaxRuns: 8}`); `dobbyreads.go:93-125` (the seed, parent and status reads that, if broken, drop the run before any leave-out rule).
  - Fix: add a row with a draft entry, a running status and dobby `a-beam` that expects `OtherRuns: 1`.

Tool calls:
1. Grepped the package's tests for `pauserecord`, `DobbyRuns` and the moved helpers, to find any other test that pins the pause-record read; my context had only the grep for pause view fields.
2. Grepped `dobbyreading_test.go`, `overview_test.go` and `wire_seams_test.go` for coverage and `DobbyRuns` use, to confirm none reaches `DobbyRuns` with a pause record.

No throwaway repositories created.
