---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/start.go#spawnOrAwaitPark
    summary: The pause, owner-machine and act-rule gates run once before the retry loop in both verbs, so a pause, adopt or cancel landing during a wait of up to the keep-warm cap still lets a later attempt wake or spawn the driver.
    fix: "In internal/loomcli/start.go spawnOrAwaitPark, after waiter.pauseBeforeRetry(ctx) and before lock.AcquireWriteLock(bootstrapLockPath), re-run the start gates the RunE runs: if err := c.refuseCovered(`run \"lym loom start\" again`); err != nil { clihelp.SetExit(ctx, output.Err(out, err.Error())); return false, false }, then if c.refuseOwnedElsewhere(ctx, out, `run \"lym loom start\" again`) { return false, false }, then if c.refuseByAct(ctx, out, `\"lym loom start\"`) { return false, false } (signatures in internal/loomcli/pausehold.go:43 and internal/loomcli/ownercheck.go:109,164). In internal/loomcli/resume.go resumeCmd's RunE, move the same three gates, with their resume retry strings, into the for loop so they run before each lock.AcquireWriteLock, or run them again after each waiter.pauseBeforeRetry(ctx). Add a row to TestResumeVerb_WaitsForThePark and to TestSpawnOrAwaitPark whose first pause sets a pause covering the task and that asserts the verb refuses naming lym tender resume with no wake and no spawn. Unverified: which test helper lays out a covering pause entry for a loomCLI receiver; the fixer finds it from the existing refuseCovered tests."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/start.go#runDriverSpawnAndWait
    summary: start over a halted run whose run lock is held, with no live strand and no driver lock, reports a start success without waiting for the lock or acting, though the entry asks both verbs to wait for a run lock on a non-running run to be released.
    fix: "In runDriverSpawnAndWait, after the mustSpawn and driverAction branches and before the spawn arms, add a branch for runLockHeld && !mustSpawn && driverAction != driverStrandLive && !driverLockHeld: read c.runHaltedAtHandBack(); when it names a halted state, release bootstrapLock, return false, false, true while waiter.mayWait(), and otherwise write the refusal output.ErrFields(out, <message naming the run lock held by post-run work and retry `lym loom start`>, map[string]any{\"kind\": shedrun.StartNotParkedKind}) and return false, false, false. Add a TestSpawnOrAwaitPark row that holds c.shedPaths.LockPath over a blocked run, releases it at the first pause and asserts the run's driver is spawned, and a row that never releases it and asserts the past-cap refusal. Update _lym/landing/summary.md's design decision that says the run lock wait is resume's alone."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/cli_test.go:110
    summary: No test fails if newLoomCLI leaves parkWait unset, if the start command stops binding --no-wait into its waiter, or if batten's child start drops --no-wait, though all three are behaviors the diff adds and the flag is fixed for consumers.
    fix: "In internal/loomcli/cli_test.go's newLoomCLI seam test at line 110, assert c.parkWait.cap, c.parkWait.now and c.parkWait.sleep are non-nil. For start's flag, add a row to TestSpawnOrAwaitPark's sibling that runs c.startCmd() with ParseFlags([]string{\"--\" + shedrun.NoWaitFlag}) over a receiver whose parkWait is a fake clock and asserts an immediate driver_not_parked refusal with no pause; unverified whether startCmd's RunE can run on newResumeBranchReceiver's receiver, since its seed and reed steps run first, so the fixer may instead have RunE pass noWait through a small named builder the test calls. For batten, extract the child start argv in internal/battencli/wire.go (the exec.Command at line 1545) into a named function or var such as childStartArgs returning []string{\"loom\", \"start\", \"--\" + shedrun.NoWaitFlag}, use it in the Spawn closure, and assert it in internal/battencli/wire_test.go."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/parkwait_test.go#TestResumeVerb_WaitsForThePark
    summary: Neither the wait's context-cancelled exit in pauseBeforeRetry nor drivingDriverWait's unreadable-record fallback has a test row.
    fix: "Add to fakeParkClock a sleepErr field its sleep returns, and add a TestResumeVerb_WaitsForThePark row whose sleep returns context.Canceled and that asserts one pause followed by the driver_not_parked refusal. Add a row that writes non-JSON bytes at shedrun.DriveWaitRecord(c.location, c.runID) with the driver lock held and a Go seed, releases the lock at the first pause, and asserts the verb waits and then spawns rather than answering the driving message."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/loomcli/start.go#runDriverSpawnAndWait
    summary: start's answer to a Go driver waiting out a network failure says nothing was changed, but by then start has seeded, run reed up, ensured or replaced the status strand, re-armed the viewer's follow state and spawned the watchdog.
    fix: "In the drivingDriverWait branch of runDriverSpawnAndWait, set fields[\"message\"] to a start-specific text that says start put no driver to work and left the driver waiting, without the claim that nothing was changed, for example by giving drivingMessage a parameter for its closing clause; keep resume's wording, whose path changes nothing before the answer. Adjust the TestSpawnOrAwaitPark wait-record row's wantIn to the new text."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/start.go#runDriverSpawnAndWait
    summary: Commit f5802f6's message says both verbs wait for a run lock to be released, which start does not do, and the change description says the opposite.
    fix: "Settled by F2: once start waits for a run lock held over a halted run, the commit message holds. If F2 is ruled out of scope instead, the fixer cannot rewrite history, so it records in _lym/landing/summary.md that start waits only for the park and the Go driver lock."
---

### [BLOCKING] The wait's gates are checked once, before a wait of minutes

**Location:** `internal/loomcli/start.go#spawnOrAwaitPark`, and `resumeCmd`'s RunE loop in `internal/loomcli/resume.go`

**Issue:** Both verbs run `refuseCovered`, `refuseOwnedElsewhere` and `refuseByAct` once, before the first attempt.
The retry loop repeats only `runDriverSpawnAndWait` or `resumeFromRunState`.
The wait now lasts up to the keep-warm cap, which is 250s on the fallback (`internal/shuttleengine/await.go:17`), where the old refusal came back within seconds.
Suppose `lym tender pause` runs while an orch waits on `lym loom resume`.
When the driver then parks, the next attempt wakes it, though the help promises "While a pause covers this task it refuses".
An adopt that moves the run to another machine during the wait lets this machine spawn or wake its driver, which breaks PATTERN-owner-machine ("Starting, resuming ... only on the entry's owner machine").
A cancel during the wait gets past the act rule in the same way.
Under the constraints section, breaking a listed PATTERN entry is BLOCKING.

### [MEDIUM] start gains no wait for a run lock over a non-running run

**Location:** `internal/loomcli/start.go#runDriverSpawnAndWait`

**Issue:** The amended entry's Delivers line says "Both verbs wait for the park, or for a run lock on a non-running run to be released".
D5's acceptance line asks for a test that `lym loom start` waits for that lock too.
Take a halted run with its run lock held, no live strand and no driver lock: `mustSpawnDriver(true, false, false)` is false (`internal/loomcli/bootstrap.go:62`), and the live-strand or driver-lock branch is skipped.
start then returns `true, false` and writes a start success envelope while nothing was woken or spawned.
The change description gives this as its own design decision ("The run lock wait is `resume`'s alone").
No added entry records that decision.
D5's prose ties the case to `resume.go`, so the entry reads two ways, which is why this is MEDIUM rather than BLOCKING.

### [MEDIUM] The wait's production wiring and batten's flag are untested

**Location:** `internal/loomcli/cli_test.go:110`

**Issue:** Every new test sets `c.parkWait` by hand and calls `spawnOrAwaitPark` with a waiter it builds itself.
If `newLoomCLI` leaves `parkWait` unset, every production wait silently turns into an immediate refusal.
If `startCmd` stops passing `noWait`, `--no-wait` on start does nothing.
Neither change fails a test.
Batten's `exec.Command(exe, "loom", "start", "--"+shedrun.NoWaitFlag)` (`internal/battencli/wire.go:1545`) has no test either.
Dropping that flag would make each batten or dobby tick block for up to the cap, which the entry exists to prevent.

### [LOW] Two exits of the wait have no row

**Location:** `internal/loomcli/parkwait_test.go#TestResumeVerb_WaitsForThePark`

**Issue:** The fake clock's sleep always returns nil, so the context-cancelled exit of `pauseBeforeRetry` (`parkwait.go:231-233`) never runs.
No row writes a corrupt wait record, so the fallback that warns and reads an unreadable record as none (`parkwait.go:244-247`) never runs either.
The change description names that fallback as a design decision.

### [LOW] start's driving answer says nothing was changed

**Location:** `internal/loomcli/start.go#runDriverSpawnAndWait`

**Issue:** `drivingMessage` ends "nothing was changed".
start reaches that answer only after steps 1 to 4 of its RunE: the seed and its commit, `reed.Up`, `ensureStatusStrand` (which may replace the status strand), `FollowRun` and the watchdog spawn.
For start the claim is false; for resume it holds.

### [LOW] Commit message claims a run-lock wait in start

**Location:** `internal/loomcli/start.go#runDriverSpawnAndWait`

**Issue:** Commit f5802f6 says "Both verbs now wait for a driver over a halted run to park, and for a run lock or a Go driver's lock to be released, then act."
start waits for no run lock (see the MEDIUM scope finding), and `_lym/landing/summary.md` says the opposite of the commit.

## Focus verdicts

- Batten's handling of the waiting-driver success: `binaryRestep` checks `driverAtWork` before it spawns (`internal/battenshed/innerrun_binaryrestep.go:94`).
  `resumeAwaitingChild` acts only on an awaiting child, while a Go driver's network wait stands over a failed run.
  So the success answer reaches batten only through a narrow race, and I judged it not a defect.
- Every path in battencli, battenshed and the dobby that runs a loom verb: the one spawn is the Spawn closure at `internal/battencli/wire.go:1545`, which passes `--no-wait`.
  batten and the dobby run no `lym loom resume`, and the lift pass's resume belongs to the unbuilt dobby-pause-lift-resume task, so no path blocks on the wait.
- The wait's exits and repeated side effects:
  - Cap expiry, a cancelled context, a failed lock re-acquire and the single release of the bootstrap lock are each correct.
  - The pusher start repeated on each resume attempt is idempotent.
  - The retiring-strand removal and the merge probe re-run only when their conditions hold again.
- The trimmed Long help: every fact the trim dropped now sits in `internal/loomcli/doc.go`, and commit bcfbbd25b gives the form cap as the reason.
  No caller-relied statement is lost.
  The wake cadence and per-verb conditions in the help, `doc.go`, `docs/overview.md` and `pattern/PATTERN-daemon-wakeups.md` match the code, apart from F2 and F6.
- `parkwait_test.go` is tier0, needs no spawn and duplicates no existing refusal test: the existing rows pin the zero-seam immediate refusal, and the new rows pin the wait.

## Rejected

- None of the lens findings was rejected.
  The code-correctness lens rated the gate finding MEDIUM; I raised it to BLOCKING because it breaks PATTERN-owner-machine.
  The code-tests lens's two untested-wiring findings merged into F3.
  The code-scope lens's F1 and the code-correctness lens's F2 describe the same defect and merged into F2.
