---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:48
    summary: The change description does not name the changed TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet among what was not run, though the latest passing verify call did not run it.
    fix: "Under `## To check by hand` in _lym/landing/summary.md, add a bullet saying TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym, whose ratchet entry for internal/battenshed/innerrun.go the change lowers from 1273 to 1271, was not run, and name the call that runs it: `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`."
    origin: handler
  - id: F2
    severity: LOW
    class: decision
    location: internal/battencli/dobbyreads.go:533
    summary: The llm-driver reading counts only a held run lock, so a live llm driver between two steps still reads as not driving and keeps its probe passes; the goal asks for a reading of a live llm driver.
    fix: "Two choices for the run's parent. Accept the narrowing: the run lock held inside a step is the only process-free sign of a live llm driver, since strand liveness needs the multiplexer, and the gap goes to the board as a note. Or build a process-free liveness reading of the llm driver strand between steps, which no record holds today."
    origin: lens:code-scope
  - id: F3
    severity: LOW
    class: design
    location: internal/shedengine/run.go:605
    summary: The dobby's new run-lock reading takes the child's run lock on every listing of an llm-driven running child, and shedengine's Step and Run take that lock with no wait, so a step starting during the probe is refused as busy.
    fix: "In internal/shedengine/run.go, in both Run (line 546) and Step (line 605), replace `lock.TryAcquireWriteLock(s.LockPath)` with `lock.AcquireWriteLockWithin(s.LockPath, lock.ProbeGrace)`, keeping the `!locked` refusal as it is. `lock.AcquireWriteLockWithin` and `lock.ProbeGrace` are exported from internal/lock (lock.go:16, lock.go:41), which run.go already imports. Unverified: whether goto.go and failedstop.go, which take the same lock the same way, also race a dobby probe; leave them unless a caller runs them while the child runs."
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: decision
    location: internal/battenshed/innerrun_haltquiet.go:91
    summary: A `none` revived marker reads as a spent revive even when a driver strand appears later in the same halt, so the once-per-episode revive of that strand's death waits for a status write or a due re-step, and never comes for a hand-back halt; the change description claims a live strand keeps its probe passes.
    fix: "Two choices for the run's parent. Accept the delay, and narrow the change description's design bullet that begins `A halted child whose driver strand is live has an unspent revive` to say it holds only for a strand present when the pass first saw the halt. Or have HaltQuiet read a `none` result as spent only while the child's reed state still records no driver strand, a file read; unverified whether battenshed can reach that record without a process, since the strand reading is the DriverStrand seam wired in battencli."
    origin: lens:code-correctness
  - id: F5
    severity: LOW
    class: consistency
    location: internal/battencli/dobbyreads.go:531
    summary: The doc comments of childDriving and childHaltQuiet state their lock-record and marker conditions only as `as passWatchesNothing reads`, leaning on another symbol, which scribe's self-contained rule forbids.
    fix: "In internal/battencli/dobbyreads.go, replace the line `// A pass watching it must also have nothing to watch, as passWatchesNothing reads.` at line 531 (childDriving) and at line 551 (childHaltQuiet) with `// No parent lock record in locks may name its run, and the run's batten-watched marker must be in step.`"
    origin: handler
  - id: F6
    severity: LOW
    class: consistency
    location: internal/dobbyengine/doc.go:90
    summary: The package doc's probe-tick bullet drops the sentence that a skipped run keeps the loop waking at the probe interval, which the new bullet's `A probe tick once its re-step is due gives the pass` rests on.
    fix: "In internal/dobbyengine/doc.go, in the bullet at lines 90-97, change `//     A probe tick once its re-step is due gives the pass.` to `//     Either run keeps the loop waking at the probe interval, so a probe tick once its re-step is due gives the pass.` without adding a line, since the file sits at the 1000-line cap."
    origin: lens:code-affected-set
---

### [MEDIUM] Changed test left unrun is not named in the change description

**Location:** `_lym/landing/summary.md:48`
**Issue:** The round's `Changed tests left unrun` section names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` as changed and not run by the latest passing verify call.
The change description's `## To check by hand` names the planning and halt tests but not this one, so the rubric's "Changed tests left unrun" bullet raises it.
The ratchet change itself is a tightening: `internal/battenshed/innerrun.go` is 1271 lines on HEAD, and PATTERN-file-length lets a ratchet entry only shrink.

### [LOW] The llm-driver reading covers a step, not a live driver

**Location:** `internal/battencli/dobbyreads.go:533`
**Issue:** The Goal asks for a process-free reading for a live llm driver.
`childDriving` counts the child's run lock, which an llm driver holds only inside a step.
The change description and the `RunView.ChildDriving` doc both say a live llm driver between two steps reads as not driving and keeps its probe passes.
The narrowing is stated openly, so it goes to the parent as a decision rather than as a scope miss to fix.

### [LOW] The run-lock probe can refuse a concurrent step

**Location:** `internal/shedengine/run.go:605`
**Issue:** `lockHeld` (`internal/battencli/dobbyreads.go:684`) probes by taking and releasing the lock with `TryAcquireWriteLock`.
`Shed.Run` and `Shed.Step` take the run lock with `TryAcquireWriteLock` and refuse with `ErrShedBusy` when it is held, with no `lock.ProbeGrace` wait.
Before this change, the dobby listing probed only the Go driver lock, whose acquirer waits `ProbeGrace` (`internal/sheddriver/driveverb.go:44`).
Now every listing of an llm-driven running child probes the run lock, so a step that starts during the probe's flock is refused.
A run-lock probe already ran elsewhere in the dobby (`childDriverLockHeld`), so the change raises how often this happens; it does not create the race.

### [LOW] A `none` marker keeps a later strand's revive waiting

**Location:** `internal/battenshed/innerrun_haltquiet.go:91`
**Issue:** `reviveDeadDriver` writes `none` when a halted child has no driver strand, and still revives a strand found dead after that marker.
`HaltQuiet` reads any found marker as spent, so once a halt reads quiet the dobby gives no probe pass that could find a strand which appeared and then died.
That revive then waits for a status write or the next due re-step; a hand-back halt records its re-step off, so it never falls due.
The change description's design decisions say a halted child with a live strand keeps its probe passes so its death is caught, which does not hold for a strand that appeared after a `none` marker.

### [LOW] Two doc comments lean on passWatchesNothing

**Location:** `internal/battencli/dobbyreads.go:531`
**Issue:** Before the diff, `childDriving`'s doc stated the parent-lock-record and batten-watched-marker conditions itself.
The diff moves them to `passWatchesNothing`, and both `childDriving` and `childHaltQuiet` now say only `as passWatchesNothing reads`.
Scribe's code-quality rule requires a doc comment to be correct to a reader who knows no other named symbol.

### [LOW] Package doc drops the waking sentence the new bullet rests on

**Location:** `internal/dobbyengine/doc.go:90`
**Issue:** The removed line `The run still keeps the loop waking at the probe interval.` is what makes the new sentence `A probe tick once its re-step is due gives the pass` true, since a quiet halt is re-read only because its run keeps `d.busy` set.
Only `drivePasses`'s doc (`internal/dobbyengine/passes.go:269`) still says so.

## Rejected

- Merge-danger door: the revived marker's new `none` value is read only by battenshed's own passes. An older binary treats any marker as a tried revive, which for a child with no strand matches what it did before. The memory record's `restep.off` key is additive under PATTERN-tolerant-records. `two-way` holds.
- Loosened check in `cmd/lym/filelength_test.go`: the ratchet entry drops from 1273 to 1271, matching the file's length. It tightens the check.
- Missing integration row for `childHaltQuiet`'s wiring (scratch dir and producer name): if that wiring were wrong, the halt would never read quiet and its passes would continue as before. That guards nothing critical under the test-economy rule.
- Focus question on the existing Go-lock skip: `childDriving` still reads the driver lock first and returns `passWatchesNothing`'s answer, the same conditions as before; the `working`, `landing` and `unsynced` rows still pin it.
- Focus question on negative cases: `TestHaltQuiet_ReadsWhetherAHaltsPassHasWorkBeforeItsReStep` covers a due re-step, a live strand (unspent revive), an unsent notice, an owed driver-dead notice, a new halt and a child back running. A dead llm driver of a running child holds neither lock, which the integration test's rows without a held lock read as not driving.
