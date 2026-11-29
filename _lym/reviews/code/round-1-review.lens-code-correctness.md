```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on one concrete input.

**Per function or branch, the case run, correct or not:**
- `newParkWaiter`, zero seams (`cap` nil), `noWait` false: `noWait` becomes true and `mayWait` is false, so the verb refuses at once. Correct.
- `mayWait`, nil waiter: false. Correct.
- `mayWait`, `cap()` returns 0: the deadline equals now, `now.Before(deadline)` is false, so the verb refuses at once. Correct.
- `mayWait`, a 10s cap on a clock that never parks: pauses run 1, 2, 4, then 3 (cut to what is left). After the last pause the clock is at the deadline, so the fifth attempt refuses. Correct.
- `pauseBeforeRetry`, ctx cancelled: `sleep` returns an error and `noWait` is set. The next attempt runs in full and refuses with `driver_not_parked`, or acts if the driver parked meanwhile. Correct.
- `pauseBeforeRetry`, wall time passing between `mayWait` and the pause so `deadline - now` is 0 or less: `time.NewTimer` with a zero or negative duration fires at once and the next attempt refuses. Correct.
- `resumeFromRunState` `refuse` closure, kind `driver_not_parked` with `mayWait` true: it releases the bootstrap lock once, writes nothing and reports the park pending. Correct.
- `refuse`, any other kind: unchanged. Correct.
- `resumeFromRunState`, halted, driver lock held, readable standing record: the driving answer is written, the lock is released once, exit 0. Correct.
- Same, unreadable record: it is warned and the verb falls to the driver-lock refusal or the wait. Correct.
- Same, run state `running` with driver lock and record: "already running"; the record is not read. Correct.
- Same, run state goes `blocked` to `done` during the wait: the next attempt reads `done` and answers success. Correct.
- `resumeCmd` loop, `AcquireWriteLock` error on a retry: the error envelope is written and nothing is left held. Correct.
- `resumeCmd` loop, repeated side effects per attempt: `startPusher` goes through `runpusher.RestartPusher` (`wiring.go:1416-1430`), so a repeat costs only a re-check. Correct.
- `resumeCmd` loop, a pause, ownership change or act-rule change during the wait: the gates are not re-run, so a later attempt wakes or spawns the driver. **Not correct** (F1).
- `runDriverSpawnAndWait`, the 15 existing failure returns widened to three results: each still releases the lock and writes its envelope with `parkPending` false. Correct.
- `runDriverSpawnAndWait`, live strand, no marker, blocked, waiter may wait: the lock is released and it returns (false, false, true) with nothing written. Correct.
- Same, the driver parks during the pause: the next attempt finds the strand live with the marker, so `parkedLive` is true, the merge probe runs and the driver is resumed. Correct.
- Same, driver lock held, no strand, the lock released during the pause: the next attempt has `mustSpawn` true, removes stale markers and spawns. Correct.
- `runDriverSpawnAndWait`, driver lock held, halted, standing record: the lock is released and `output.Ok` is written with exit 0. It returns false, so `RunE` writes nothing more. The envelope is correct. The message, though, says "nothing was changed" after start has already seeded, run `reed.Up`, ensured or replaced the status strand, re-armed `FollowRun` and spawned the watchdog (F3).
- `runDriverSpawnAndWait`, run lock held, no live strand, no driver lock, state blocked: `mustSpawn` is false and the strand/driver-lock branch is skipped. It returns (true, false, false), so start reports success while it did nothing and never waits for the run lock. **Not correct** (F2).
- `spawnOrAwaitPark`, proceeded: it releases the lock once and returns. Correct.
- `spawnOrAwaitPark`, refused: the lock was already released and the envelope written; there is no second release. Correct.
- `spawnOrAwaitPark`, park pending then `AcquireWriteLock` failing: the error envelope is written and nothing is held. Correct.
- `spawnOrAwaitPark`, the gates in `startCmd` (`refuseCovered`, `refuseOwnedElsewhere`, `refuseByAct`, seed, reed up, status strand) run once before the loop. A pause or adopt that lands during the wait is not seen by later attempts. **Not correct** (F1).
- `startCmd` step 7, success: `startSuccessFields` runs after the lock is released, as before. Correct.
- `drivingDriverWait`, `driverLockHeld` false: returns false without reading. Correct.
- `drivingDriverWait`, lock held, no record (`standing` false): returns false. Correct.
- `drivingDriverWait`, record present but the driver lock released between the two probes (`driverGone`): returns false and the wait goes on. Correct.
- `drivingMessage`: formats `Class`, `Producer`, `Since` in UTC. Correct.
- `parkWaitCap`, strand env unset: `agentname.Parse` fails, the fallback is `DefaultAwaitCap` (250s), logged at Debug. Correct.
- batten Spawn closure: argv is `loom start --no-wait`, so a not-parked child is refused at once and maps to `ErrChildNotParked`. Correct.

**Findings:**

- **F1. MEDIUM, design.** `internal/loomcli/resume.go:331-361` and `internal/loomcli/start.go:592-604, 679`.
  - Summary: the pause, ownership and act-rule gates run once before the retry loop, and no attempt repeats them. The wait can last up to the keep-warm cap (`DefaultAwaitCap` is 250s, `internal/shuttleengine/await.go:17`), several times longer than the old window of seconds. A `lym tender pause`, an adopt to another machine or a cancel that lands during the wait still lets the next attempt wake the parked driver or spawn a Go driver.
  - Consequence: the refusal the help text promises ("While a pause covers this task it refuses") and the owner-machine rule can be bypassed.
  - Evidence: `resume.go:331-341` checks `refuseCovered`, `refuseOwnedElsewhere` and `refuseByAct` once, then the loop at 351-361 calls only `resumeFromRunState`. `start.go` does the same gates before `seedAndCommitBootstrap`, and its loop in `spawnOrAwaitPark` (`start.go:512-527`) re-runs only `runDriverSpawnAndWait`.
- **F2. MEDIUM, design.** `internal/loomcli/start.go:399-434, 503`.
  - Summary: start over a halted run whose run lock is held, with no live strand and no driver lock, returns `proceeded=true, putDriverToWork=false`. It writes a start success envelope, never waits for the run lock and never acts, though the entry asks both verbs to wait for a run lock on a non-running run.
  - Evidence: `mustSpawnDriver(true, false, false)` is false (`bootstrap.go:62-63`). The `else if driverAction == driverStrandLive || driverLockHeld` branch is skipped, and the handshake runs only when `mustSpawn`, so it falls through to `return true, mustSpawn || parkedLive, false`.
- **F3. LOW, consistency.** `internal/loomcli/start.go:414-419`, `internal/loomcli/parkwait.go:253-255`.
  - Summary: start's driving-driver answer says "nothing was changed", but before it start has already run `seedAndCommitBootstrap`, `reed.Up` and `ensureStatusStrand` (which may replace the status strand), re-armed the viewer's follow state and spawned the watchdog.
  - Evidence: the `startCmd` `RunE` steps 1-4 at `start.go:604-660` run before `spawnOrAwaitPark`.

Tool calls:
1. Read `start.go:436-505` and the `startPusher` wiring (`wiring.go:1416-1430`). The context lacked the handshake tail, which I needed to confirm the fall-through return for F2, and the pusher start, which I needed to judge whether repeating it per attempt is safe.
