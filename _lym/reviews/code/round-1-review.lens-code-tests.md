```yaml
lens: code-tests
outcome: reported
```

**Lens list: each critical behaviour and the test that pins it**

1. **A board-decided parent is read again once forgotten, and an origin-recorded parent stays cached** (`DobbyParents.Of`, `ForgetBoardAnswers`, `hubgeom.ParentOfRecorded`):
   - `TestDobbyParents_ReadsABoardDecidedParentAgainOnceForgotten` (`internal/battencli/dobbyreading_test.go:144`) pins it.
   - The test would fail if a board answer were cached as recorded, or if `ForgetBoardAnswers` cleared nothing.
   - Keeping the origin-recorded answer forever is a cost matter, not a critical one, so it needs no test of its own.
2. **The dobby forgets board answers at the head of every tick.** The `TickStarts` wiring in `internal/beamcli/dobbydeps.go:485-488` is what removes #407. **No test pins it.** If the call were dropped, the new battencli test would still pass. `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` (`internal/beamcli/dobbydeps_integration_test.go:1020`) already drives `deps.TickStarts()` but asserts only the run settings.
3. **The batten driver-lock refusal exits 82:**
   - `TestRunCmd_HeldRunLockRefusesNamingTheLockPath`, row "a batten driver holds the driver lock" (`internal/battencli/run_test.go:162-166`) pins it.
   - The existing rows pin that the run-lock refusals still exit 1.
4. **`DriveVerb` returns `RefusalExit`, and 1 when the field is zero, so the loom driver's exit is unchanged:**
   - `TestDriveVerb`'s new row (`internal/sheddriver/drive_test.go:1495`) pins the non-zero case.
   - The existing first row pins the zero-means-1 case.
   - **Focus verdict: not a duplicate of the battencli row.** The sheddriver row pins sheddriver's own public contract, the zero default that the loom driver relies on included. The battencli row pins batten's wiring of `PassExitDriverLive`, which the sheddriver row cannot reach. Each is the public surface of a different module.
5. **The dobby counts exit 82 as no failing pass and sends no notice:** the "a covered or live-driver exit counts no failure and sends no notice" subtest of `TestDrivePasses_ExitHandling` (`internal/dobbyengine/passes_test.go:751`) pins it. The diff folds the new code into the existing case instead of adding a test.
6. **The run watch stays silent on a batten stop while the batten driver's lock is held:** `TestRunWatch` row `ABattenStopItsLiveDriverSettlesIsNeverTold` (`internal/dobbyengine/runwatch_test.go:569`) pins it.
7. **The run watch tells a stop once the driver lets go of the lock, and tells a covered pause at once:**
   - `TestRunWatch` row `ABattenStopIsToldOnceItsDriverLetsGoOrAPauseCoversIt` (`internal/dobbyengine/runwatch_test.go:580`) pins it.
   - The `!run.CancelMarker` branch has no row of its own. That is a single branch, so it is no finding.

The diff adds no narrow test that one broad test could hold. The run-watch, exit-handling, `DriveVerb` and held-lock changes are all rows or cases in existing table tests. The new battencli test is the first test of `DobbyParents` itself.

**Findings**

- **MEDIUM, class design, `internal/beamcli/dobbydeps.go:485`.** No test pins that the dobby's `TickStarts` calls `parents.ForgetBoardAnswers()`.
  - This wiring is what fixes #407: the prime dobby would otherwise keep listing a beam member. Dropping it would bring the bug back with every test still green.
  - The tier-0 unit test calls `ForgetBoardAnswers` by hand (`internal/battencli/dobbyreading_test.go:167`).
  - Fix: add a check to `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` (`internal/beamcli/dobbydeps_integration_test.go:1020`, which already calls `deps.TickStarts()` at line 1042):
    - before the tick, a board-decided parent read through the deps (`deps.Tasks`'s `Parent`) answers the prime;
    - after the board moves the task under a beam and `deps.TickStarts()` runs, it answers the beam.

Tool calls:
1. `grep` for `TickStarts` and `ForgetBoardAnswers` in tests: the manifest had no test of the `TickStarts` wiring.
2. `sed internal/beamcli/dobbydeps_integration_test.go:1000-1060`: to read the one test that drives `deps.TickStarts()`, which the manifest lacked.
3. `sed internal/battencli/dobbyreading_test.go:95-140`: to see whether an existing `DobbyParents` test could hold the new case; the manifest had only the diff hunk.

I created no throwaway repository.
