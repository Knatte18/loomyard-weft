```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, find the test row that fails when it breaks.

## Per-behaviour list

| Behaviour | Test that pins it |
|---|---|
| A tick writes its listing to the record and rewrites it when the listing changes (`recordListing` in `drivePasses`) | `TestDrivePasses_RecordsTheListingItRead` (internal/dobbyengine/passes_test.go:556) |
| `recordListing` skips the write when the listing equals the last one written (`reflect.DeepEqual` guard) | none |
| `recordListing` clears `listingWritten` after a failed write and writes again next tick; the failure is logged once per episode | none |
| An empty `ListingPath` records nothing | none. Other `newPassHarness` tests run with an empty path and pass, but no test asserts that nothing is written. |
| `ReadListing` reads an absent file as not found | covered indirectly by the not-live half of `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing`, though that half never calls `ReadListing` |
| `ReadListing` reads an undecodable file as not found and logs at Debug | none |
| `DobbyViewReader.runs` draws a live dobby's runs from the record | `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing` (dobbyruns_integration_test.go:355). The listed-only slug appears only when the runs come from the record. |
| `DobbyViewReader.runs` probes each listed run's driver lock again | none. The listed run has `DriverLockHeld` false and no driver lock is held, so removing the probe loop leaves the test green. |
| A live dobby with no listing record falls back to `readDobbyRuns` | none |
| A dobby that is not live has its runs read from the run files | partly: the same test asserts `len(got) == 0` over a hub with no runs. That fails only if the not-live path drew from the record. A `readDobbyRuns` that returned nil would also pass. |
| `readDobbyRuns` / `dobbyRunViews` with nil acts starts no pusher and settles no code tip | none |
| With nil acts, a run whose code tip would not settle stays in the listing | none |
| `DobbyRunsOf` still starts the pusher of a pair this machine owns (acting path after the refactor) | `TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns` (dobbyruns_integration_test.go:310–311) |
| `BuildView` fills `PushOwed`/`PushOwedError` and `CodeTipOwed`/`CodeTipMachine` from the verdict reason, and nothing for other reasons | `TestBuildView` row `ARunCarriesTheOwedPushOrCodeTipItsVerdictWaitsOn` (internal/dobbyengine/view_test.go:292) |
| The verdict survives the JSON round trip through the record (push-owed fields) | `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing`, whose `want` carries `PushOwed` and `PushOwedError` (dobbyruns_integration_test.go:393). The code-tip fields travel the same way but no test round-trips them. |
| `runOwes` words the push-owed (with and without error) and code-tip (truncated, with machine) cells | `TestDobbyRunCells_ReadsTheRunsFromDisk`, constants `owesPush` and `owesTip` (overview_test.go:319, 334–337). The push-owed case without an error has no row; it had none before the diff either. |
| `DobbyRunCells` no longer judges any run | structural: the verdict seam is gone. No assertion needed. |
| `ListingPath` set in `hubgeom.DobbyGeometry` | the live-path integration test writes to `geom.ListingPath` and reads it back through the reader |
| New `ViewRun` JSON keys in `lym beam status` | none, but it is additive output with no reader in the code |

The removed "verdict does not read" case in overview_test.go is not a loosened check. The behaviour it pinned (an unreadable verdict gives an empty Owes cell plus a Debug log) went away with the code.

## Findings

1. **MEDIUM, design (test coverage).** Location: internal/battencli/dobbyreads.go:278 (`readDobbyRuns`) and :473 (`acts != nil` guard).
   - Nothing pins the board entry's central promise that the view reader acts on no run. No test fails if `readDobbyRuns` passed non-nil acts, or if `dobbyRunViews` dropped the `acts != nil` guard and started pushers or settled code tips anyway.
   - Evidence: `TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns` (dobbyruns_integration_test.go:300–352) drives only the acting `DobbyRuns`. No test calls `readDobbyRuns` or `dobbyRunViews`; grep found none.
   - Fix: add a row to that table that reads the "RunOwnedHere" hub through the read-only path and asserts no pusher was asked for. For example, give `dobbyRunViews` a recording `runActs` in the acting row and nil in the new row, or drive `DobbyViewReader.Read` on a dobby that is not live and assert no pusher runs for the pair.
2. **LOW, design (test coverage).** Location: internal/battencli/dobbyreads.go:868–872 (driver-lock re-probe in `DobbyViewReader.runs`).
   - Nothing pins the re-probe of each listed run's driver lock. The live test's listed run has `DriverLockHeld` false and no lock is held, so deleting the loop leaves the test green.
   - Evidence: dobbyruns_integration_test.go:364–397.
   - Fix: in the live half, hold `shedrun.DriverLock(h.Location, "listed-only")` with `lock.AcquireWriteLock` while the record says `DriverLockHeld: false`, and expect `PassInFlight: true`.
3. **LOW, design (test coverage).** Location: internal/battencli/dobbyreads.go:862–877 and internal/dobbyengine/listing.go:65–72.
   - The reader's fallbacks are unpinned:
     - a live dobby with no listing record reading the run files;
     - an undecodable record reading as absent;
     - the not-live path showing real runs.
   - The test's not-live assertion runs over a hub with no runs (`len(got) != 0`), so a `readDobbyRuns` that returned nil would pass it.
   - Evidence: dobbyruns_integration_test.go:384–386. grep found no other `ReadListing` test.
   - Fix:
     - give the hub one batten run (seed and status, as in the pusher test) so both halves have a run-file run with a known slug;
     - add a step that holds the dobby lock with the record removed, and one with the record holding invalid JSON;
     - expect the run-file run in each.
4. **LOW, design (test coverage).** Location: internal/dobbyengine/listing.go:78–87 (`recordListing`).
   - Two behaviours are unpinned:
     - the write-only-when-changed guard (`listingWritten &amp;&amp; reflect.DeepEqual`);
     - the retry after a failed write (`listingWritten = false`).
   - `TestDrivePasses_RecordsTheListingItRead` changes the runs between its two ticks, so it would pass if every tick wrote, or if a failed write were never retried.
   - Evidence: passes_test.go:553–583.
   - Fix: add a third tick with unchanged runs after removing the record file, and expect `found == false`, which pins the skip. Add a step where `ListingPath` sits under a file path so the write fails, then point it back and tick with the runs unchanged, and expect the record, which pins the retry.

Tool calls:
- grep of `*_test.go` for `readDobbyRuns`, `dobbyRunViews`, `ReadListing`, `recordListing`, `ListingPath`, `runOwes` and the new ViewRun fields, plus a read of dobbyruns_integration_test.go:300–352. My context did not show which tests call the new symbols, nor the body of the pusher test the new live test sits beside.
