---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/parent.go#unrecordedBlockers
    summary: A run that records its landing and finishes between the RunPastFinalize read and the RunLanding read (or between RunLanding's status read and its lock probe) still gets a refusal recorded, so the false notice remains possible in a narrower window
    fix: "In unrecordedBlockers (internal/runpusher/parent.go), when p.RunLanding(run) answers false, read p.RunPastFinalize(run) again and `continue` when it now answers true; only then append the blocker with landing false. A run that finished between the reads then reads as past and is skipped, while a halted run (status blocked/failed/paused) or a dead driver (running, both locks free) still reads not past and is refused. Add a row to TestSettleParent_UnrecordedLandingCommit in internal/runpusher/parent_settle_test.go whose RunPastFinalize fake answers false on its first call and true after, with RunLanding false, and assert no refusal is recorded and no tip-two push is made. Unverified: that the new row fails against the current code, which it should, since the current code reads RunPastFinalize once."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/runpusher/parentseams.go#parentSeams
    summary: The live RunLanding seam, the part that decides between waiting and refusing (status state, run id segment of the lock paths, held and free locks, absent lock directory), is exercised by no test; a wrong path or state there silently brings back the false notice the diff fixes
    fix: "Add one table test in internal/runpusher (package runpusher, beside seams_test.go) that builds a hub location with lymcwd and a standing pair named for the run, writes its status with state.WriteJSON (or the shedengine status writer) at shedrun.StatusFile(pair, run), and calls parentSeams(target).RunLanding(run) with rows: status running with shedrun.DriverLock(pair, run) held by lock.AcquireWriteLock in the test (want true); running with shedrun.RunLock(pair, run) held (want true); running with both locks free (want false); status blocked with the driver lock held (want false); running with no scratch directory (want false). Release held locks via t.Cleanup. Unverified: which test kit builds a standing pair worktree that pairOf accepts (worktreeGone reads its .git entry); fabrickit or locationkit are the candidates and were not read."
---

### [MEDIUM] Refusal still recorded when the run finishes between the liveness reads

**Location:** `internal/runpusher/parent.go:526-542`, `internal/runpusher/parentseams.go:267-283`

**Issue:** `unrecordedBlockers` reads the ledger entry, then `RunPastFinalize`, then `RunLanding`, each at its own moment, and `RunLanding` itself reads the status before it probes the locks.
Finalize writes the landing record inside the Finalize row (`landingshed/finalize.go:976-991`), and the status turns done only after that.
A pass that reads `RunPastFinalize` as running and then reads `RunLanding` after the run has ended (status done, locks released) sees `landing: false` and records the refusal over a landing that is already recorded.
The board entry asks that a notice go out only once the run has halted or its driver is dead, so this is the same false notice in a smaller window.
A re-read of `RunPastFinalize` after a false `RunLanding` closes both orderings.

### [MEDIUM] The live RunLanding seam has no test

**Location:** `internal/runpusher/parentseams.go:267-283`

**Issue:** `TestSettleParent_UnrecordedLandingCommit` replaces `RunLanding` with a fake that returns a fixed bool, so nothing runs the real seam: the `StateRunning` check, the lock paths built from `run` (which must resolve to the same scratch segment the driver's `shedrun.SelfRunID` and the loom run id give), `lockHeld`'s absent-directory branch, and the driver-lock-then-run-lock order.
The bug this diff fixes broke before, and a broken seam would bring it back with no test failing: a seam that always answers false restores the false notice.
The rubric's test-economy rule caps this at MEDIUM.

## Rejected

- Lens code-correctness F2 (run-lock probe can make a no-grace run-lock acquirer refuse as busy): the run lock is probed only when the status reads running, the driver lock is free and an unrecorded landing commit stands, so the window is a moment in a rare state. A busy refusal is transient and no halt (`loomcli/halt.go:112`), and the probe has the same shape as the existing run-lock probes in `battencli/wire.go:178`, `pairteardown/teardown.go:941` and `battencli/dobbynotice.go:375`.
- Handler: `lockHeld` duplicates the identical helpers in `battencli/dobbyreads.go:597` and `fabriccli/anchordeps.go:439`. Moving one shared helper into `internal/lock` would touch packages outside this task, and the diff follows the established per-package pattern.
- Handler: a run sent back to an earlier row after its landing commit, running with a live driver, would keep the push owed without a refusal. No path I read moves a run back past Finalize once it has landed, and the owed state still reaches dobby's owed summary (`dobbyengine/pushsummary.go:215`), so the push is not silently lost.
