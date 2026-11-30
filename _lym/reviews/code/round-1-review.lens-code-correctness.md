```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Per-function list**
- **`settleParkedRuns`, case `!parked`:** a run that was parked earlier now reads unparked. `next` becomes zero and gets written. Correct.
- **`settleParkedRuns`, case `DependencyPending`:** a parked run with a dependency pending and no pass in flight calls `CloseParked`. Under the real wiring it is always refused (F1). There is also no `ChildDriverLockHeld` guard (F2).
- **`settleParkedRuns`, `updatePark` error:** the tick returns the error, and `loop.go:642` logs it once per episode and goes on. Every step after it is skipped, `startReady` included. This matches the other state-error steps, so no finding.
- **`closeParked`:** a `CloseParked` error is logged once per episode and returns false, so the next tick retries. Correct in itself.
- **`resumeParkedRuns`, a run with nothing pending, no lock, verdict `parked`, a free slot:** it counts the resume, spawns, records the flight and counts the slot. Correct.
- **`resumeParkedRuns`, `MaxRuns` = 0:** `running &gt;= 0` breaks, so nothing resumes. This matches `startReady`. Correct.
- **`resumeParkedRuns`, `ResumePass` spawn error:** `Resumes` was already incremented and `Closed` cleared, then `passExited` counts a failure. Spawn failures spend the cap even though no pass ran (F4).
- **`resumeParkedRuns`, verdict held, pause covers, or owned elsewhere:** the `Reason != ReasonParked` check skips the run. Correct.
- **`resumeParkedRuns`, at the cap:** the notice is posted once `CapNoticed` is unset, and the run is skipped. Correct, except for the post-failure log (F5).
- **`noticeParkResumeCap`, both seams nil:** it returns and records nothing. No-op. Correct.
- **`noticeParkResumeCap`, failed post:** a `logger.Warn` fires on every tick (F5).
- **`slotsTaken` / `runsInFlight`:** a parked run awaiting resume takes no slot. With a resume in flight it takes one, unless a dependency is pending, in which case `NoSlot` drops it even while resuming (F6).
- **`BuildView` with in-flight always false:** a run in the window between the resume spawn and batten taking its driver lock reads as taking no slot. Minor, and documented. No finding.
- **`DobbyRuns`, `DependencyPending` and `NoSlot`:** with the entry absent from the board, nothing is pending. Correct, as `Pending` counts it.
- **`DobbyRuns`, `ChildDriverLockHeld` with no pair here:** `lockHeld` returns false when the directory is missing. Correct.
- **`passArgs`:** all four combinations are correct.
- **`CloseParked` wiring:** with the pair gone, `pairLocation` errors and the close is retried every tick. Benign.
- **`Teardown.parked` / `settledForSessionDown`:**
  - Under the dobby's own call: refused (F1).
  - On a hand `lym reed down` with the mark committed while a resumed driver works: the parked check returns before `quiet()` (F3).
  - On a `ReadRun` read error: `reed down` now fails for runs that are not parked at all (F7).
- **`runNotices` / `severeHalts` parked skip:** correct.

**Findings**

**F1. BLOCKING, design.** `internal/beamcli/dobbydeps.go:462` (`CloseParked` over `reedcli.DownWorktree`), with `internal/pairteardown/skip.go:118-127`.
- The dobby's close of a parked run is always refused, so a parked run's processes, session and window are never ended.
- Evidence:
  - `settledForSessionDown` returns false as soon as `battenAlive` is true, before the parked check.
  - `registeredBattenAlive` (`teardown.go:833-857`) is true when batten's status reads running and a live dobby record stands under the parent. A parked run's batten state stays running, and the caller is that very dobby.
  - So `EndBeforeSessionDown` returns `ErrRunRunning` on every tick, and `closeParked` retries forever.
  - The tier2 test registers no dobby, so it never meets this path.

**F2. MEDIUM, design.** `internal/dobbyengine/parked.go:150`.
- The close guard checks `inFlight`, `DriverLockHeld` and `CancelMarker`, but not `ChildDriverLockHeld`.
- A resumed run whose pass has exited, whose child driver still holds its lock (mark not yet cleared), and whose dependency reads pending again gets closed. A resume resets `Closed` to false at `parked.go:220`, so this can happen.
- If F1 is fixed, that close ends a live driver mid-row. Before it, `awaitRunLockOrPass` (`skip.go:169`) blocks the dobby's tick for up to `runLockWait`.
- The doc's own resuming rule (`parked.go:117-120`) counts the child lock as resuming.

**F3. MEDIUM, design.** `internal/pairteardown/skip.go:133-136`.
- The parked short-circuit settles the run before `quiet()`.
- Between a resume and the committed clear of the mark (the mark stays committed while the child driver works), a hand `lym reed down` with no pause ends the live resumed driver and its strand, if the batten record is gone or the dobby is down.
- The `ParkedRunWithALiveDriverStrandWaitsThenEnds` row (`sessiondown_test.go:+29`) pins that. D6 ends a parked run's processes only while a dependency is pending, but this check never reads whether one is.

**F4. LOW, design.** `internal/dobbyengine/parked.go:220-228`.
- `Resumes` is incremented and `Closed` cleared before `ResumePass` is called.
- A spawn error still counts against the cap, so three spawn failures stop resumes and post a dead-driver notice saying the run was "resumed 3 times… with the park mark still committed", which is not what happened.

**F5. LOW, design.** `internal/dobbyengine/parked.go:252-253`.
- A failed cap-notice post logs `logger.Warn` on every tick with no state change.
- This breaks the Warn-once-per-episode policy (PATTERN-child-processes, Log levels). An `EpisodeSet` such as `parkCloses` fits here.

**F6. LOW, design.** `internal/battencli/dobbyreads.go:339-341` with `internal/dobbyengine/starts.go:373`.
- `NoSlot` is set for every parked run with a dependency pending, whether or not a resume of it is in flight or its batten or child driver lock is held.
- A resume whose dependency turns pending again mid-resume holds a live driver but takes no slot, so the dobby can start another run past `beam.max_runs`.

**F7. LOW, design.** `internal/pairteardown/teardown.go:257-264`, used at `skip.go:133`.
- `parked` calls the full `ReadRun` (owners, identity, owed pushes, origin code tip, parent-holds reads, and more) just to learn the park mark.
- Any read error there now fails `lym reed down` for a run that is not parked at all and would have passed `quiet()` before this change.

Tool calls:
1. `sed`/`grep` over `pairteardown/teardown.go` (`registeredBattenAlive`), `battencli/dobbyreads.go` (`lockHeld`) and `dobbyengine/loop.go` (tick error handling). My context showed `registeredBattenAlive` only up to its first lines, did not have `lockHeld`'s body, and did not show how a tick error is handled.
