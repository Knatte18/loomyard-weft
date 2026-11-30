```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, output, doc or behaviour the diff changes, I checked what calls, reads or describes it.

**Per change, the set found:**

- **`slotsTaken(runs, record, inFlight)` gained an `inFlight` parameter.** Its two callers, `runsInFlight` (`internal/dobbyengine/starts.go:353`) and `BuildView` (`internal/dobbyengine/view.go:141`), are both updated, and no test calls it directly. Covered.
  - The `startReady` doc comment (`internal/dobbyengine/starts.go:90-106`) still lists only these exemptions: owned elsewhere, a pawl run without its hold, and an entry done or gone. It does not list a parked run awaiting its resume. Not covered: finding 3.
- **`RunView.NoSlot` is now also set for a parked run with a dependency pending** (`internal/battencli/dobbyreads.go:339-341`).
  - `dobbyengine/doc.go` gains a bullet. Covered.
  - The field's own doc (`internal/dobbyengine/passes.go:90`) still says NoSlot is "a pawl run whose landing hold does not stand". Not covered: finding 2.
  - `HubSlots` does not read NoSlot. Whether the hub count should leave out a parked run is a scope question, so I leave it to the scope lens and the handler.
- **New `RunView` fields `DependencyPending` and `ChildDriverLockHeld`.** They are set in `DobbyRuns` and read in `parked.go` and `slotsTaken`. No other reader. Covered.
- **New `RunState.Park` (`ParkState`) in the state record.** It uses `omitzero` and goes through `UpdateState`, and the record stays tolerant. When a run leaves the listing, `recordOwed` drops its entry, and with it the park memory. Covered.
- **New `Deps.ResumePass`, `ParkResumeCap` and `CloseParked`.** All three are wired in `beamcli/dobbydeps.go:458-469`. Covered.
- **`spawnPass` takes `args`; new `passArgs`.** The only callers are `dobbydeps.go:456` and `:459`. `battencli/cli.go:631` is a different `spawnPass`. Covered.
- **New `Teardown.parked` seam.** It is wired in `New` (`teardown.go:257`) and in `fakeSubstrates`. The other `Teardown` literals are in `archive_test.go:81`, `awaitrunlock_integration_test.go:109` and `cancel_test.go:251`. None of them reaches `settledForSessionDown`; the awaitrunlock one calls `awaitRunLockOrPass` only. Covered.
- **`EndBeforeSessionDown` now passes a parked run that has no live batten.**
  - Updated to match: `skip.go` doc, `pairteardown/doc.go` and `reedcli/doc.go`. Covered.
  - `TestEndBeforeSessionDown` call orders are updated. These are not loosened checks, because each row adds the `parked` call.
  - The `lym reed down` help text (`internal/reedcli/up.go`, `downCmd` Long) still lists the old pass cases only. Not covered: finding 1.
  - `lym beam down --all` reaches the same check. It still says "as `lym reed down` does", so it stays true.
  - Nothing under `docs/` describes these pass cases.
- **`runNotices` and `severeHalts` now skip a parked run.** The `runNotices` doc is updated, and `severeHalts` gets an inline comment. Covered.
- **PATTERN rules.**
  - The run-fsm background says only a goto, a cancel and the resume pass set the park aside. The new readers judge with an empty `Aside`, so they agree.
  - Child-processes: the close goes through `EndSparing`. Covered.
  - No PATTERN changes are declared, and none are needed.
- **Commit messages.** There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and the range needs none. The messages match the diff.

**Findings:**

1. **MEDIUM, consistency.** `internal/reedcli/up.go`, `downCmd` Long text. The user-facing `lym reed down` help still lists only: a pause, a done entry, a finished Finalize with batten gone, or a run not running. It omits the new pass for a parked run with no live batten. So the help contradicts the behaviour the diff adds to `settledForSessionDown` (`internal/pairteardown/skip.go:133-136`). Evidence: `internal/reedcli/up.go` around lines 170-185, "It does so when a pause covers the pair, when its board entry reads done, when it finished its Finalize and batten is no longer running, or when the run is not running."
2. **LOW, consistency.** `internal/dobbyengine/passes.go:90`. The `RunView.NoSlot` field doc still defines NoSlot as only "a pawl run whose landing hold does not stand". `DobbyRuns` now also sets it for a parked run with a dependency pending (`internal/battencli/dobbyreads.go:339-341`).
3. **LOW, consistency.** `internal/dobbyengine/starts.go:90-106`. The `startReady` doc comment lists which runs the count leaves out. It omits the parked run awaiting resume that `slotsTaken` now leaves out (`internal/dobbyengine/starts.go:373`).

Tool calls:
- A grep for the callers of `slotsTaken`, `Teardown` literals, docs naming `reed down`, and `spawnPass` callers. My context held only the definitions, not every caller.
- A read of the `Teardown` literal in `awaitrunlock_integration_test.go`, `docs/overview.md`, and the callers of the session-down check. I needed to know whether a literal without the `parked` seam reaches the new check, and whether a doc describes it.
- A read of the `severeHalts` doc, the `NoSlot` field doc and the `doc.go` slot bullets, to confirm the stale field doc.
