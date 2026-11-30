---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/pairteardown/skip.go#settledForSessionDown
    summary: The dobby's CloseParked is always refused, so a parked run's processes, session and window are never ended. registeredBattenAlive reads a running batten state plus the caller dobby's own live record as a live batten, and settledForSessionDown returns false on that before it reaches the parked check.
    fix: "In settledForSessionDown, read t.parked(slug) before the battenAlive branch. For a parked run, settle when no live process record of the slug carries runproc.RoleBatten (t.ownedProcesses(slug) with hasRole), skipping registeredBattenAlive's fallback that reads batten's running state plus a live parent dobby as alive, and when t.quiet(slug) reports neither goDriver nor loop, so a held Go-driver lock or step loop still refuses (see F3). A live driver strand alone still passes. Keep the order for a run that is not parked. Update the skip.go and pairteardown/doc.go docs to match. In integration_parkedreeddown_test.go, register a live runproc.RoleDobby record under the run's parent and seed a running batten record before the committed-mark down, so the test reaches this path. Release the held driver lock before that down, since F3's fix refuses a down under a held Go-driver lock. Unverified: which hubforge or runproc helper registers a dobby record in a tier2 fixture."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/parked.go:252
    summary: A failed resume-cap notice post logs logger.Warn on every tick with no state change, which breaks PATTERN-child-processes' Log levels rule that a failure repeating each tick warns once per episode. The record-failure Warn at line 257 repeats the same way.
    fix: "Add a logger.EpisodeSet field to daemon (beside parkCloses), for example parkCapNotices. In noticeParkResumeCap, call its Fail(run.Slug, ...) on a failed post and on a failed updatePark, and Recover(run.Slug, ...) once the post and the record succeed. Replace both logger.Warn calls."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/pairteardown/skip.go#settledForSessionDown
    summary: The parked short-circuit returns before t.quiet, so a hand `lym reed down` with no pause ends a resumed run's live Go driver. The mark stays committed until D5 step 3 clears it, and the check never reads whether a dependency is pending. D6 ends a parked run's processes only while Pending lists a dependency.
    fix: "With F1's change, a parked run settles only when t.quiet reports no goDriver and no loop, so a resumed driver holding its driver lock is refused as running. Change the sessiondown_test.go row ParkedRunWithALiveDriverStrandWaitsThenEnds to keep the strand and add a row ParkedRunWithAHeldDriverLockRefuses (quiets goDriver true, wantErrIs ErrRunRunning). Unverified: whether the new row fails against the current code. Change the integration test's header line saying a held driver lock does not change the outcome."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/parked.go:150
    summary: The close guard checks inFlight, DriverLockHeld and CancelMarker but not ChildDriverLockHeld. A resumed run whose child driver still holds its lock, and whose dependency reads pending again, is closed mid-row. A resume resets Closed, and DownWorktree's run-lock wait can stall the dobby's tick for up to runLockWait.
    fix: "Add `&& !run.ChildDriverLockHeld` to the close condition in settleParkedRuns, and name the child driver lock in its doc comment and in doc.go's close bullet. Add a TestParkedRuns row: a parked run with a dependency pending and ChildDriverLockHeld true gets no close, and once the lock reads free the next tick closes it."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/parked.go#resumeParkedRuns
    summary: "The board entry carries two orch corrections dated 2026-11-30 that the decision record lacks, and the diff builds neither. \"Hub cap\": a parked run holds no slot under beam.hub_max_runs, and a resume takes a slot under both caps. HubSlots still counts a parked run, resumeParkedRuns checks no hub cap, and the change description calls this deliberate. \"Paused parked runs\": a pause-intent parked run reads Paused above Parked, so resumeParkedRuns never resumes it, and `lym tender resume` refuses it."
    fix: "Leave the code in place and defer this finding to the run's parent. Only the parent can rule whether the two board corrections bind this run, and that ruling is outside the fixer's write surface. The record takes no new entry once this review has begun, so the parent files a correction the record lacks as a board note for a new task."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyreads.go:336
    summary: "DobbyRuns' new readings have no test. These are DependencyPending over the current depends_on, NoSlot for a parked run with a dependency pending, and ChildDriverLockHeld read for a parked run only. Every engine test sets them by hand in parkedRun, so the wiring the slot rule rests on is unpinned, including the criterion's dependency added to depends_on after Ahead-Check."
    fix: "Add a battencli test of DobbyRuns at the tier its existing tests use. One parked run's entry lists a dependency slug that is not done on the board, added to depends_on after the run started, and one parked run lists none. Assert DependencyPending and NoSlot true on the first and false on the second, and assert ChildDriverLockHeld true only for the parked run whose child driver lock the test holds. Unverified: which existing DobbyRuns fixture seeds a committed park mark. If none does, seed it as integration_parkedreeddown_test.go does."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/parked_test.go#TestParkedRuns
    summary: Branches the diff adds have no test row. The close skips a run with a pass in flight or a cancel under way. A run reading unparked drops its park memory. Resume skips a run while the catch-up is owed or the run is recorded OwnedElsewhere. A failed ResumePass spawn goes through passExited. A failed cap-notice post is retried with CapNoticed unset. severeHalts skips a parked run.
    fix: "Add rows to TestParkedRuns. No close while a held pass of the run is in flight, or while CancelMarker is set. A parked run that later reads runningRun drops its Park memory to the zero ParkState. No resume while d.catchUpOwed is set, or for a run whose state entry has OwnedElsewhere. A ResumePass that returns an error counts one failing pass in the state record. A RunNotices.Post that fails once leaves CapNoticed false and posts again on the next tick. Add a severeHalts row in severe_test.go: a parked running run gets no stall chase."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/integration_parkedreeddown_test.go#TestIntegrationParkedReedDown_ClosesTheSessionOnlyOnceTheMarkIsCommitted
    summary: "The tier2 criterion \"a crash after the mark's commit leaves a parked run whose session the next pass closes while a dependency is pending\" has no tier2 test of the dobby's close. The test drives reedcli.DownWorktree by hand with no dobby record, the gap F1 slipped through."
    fix: "After F1's change, extend the tier2 test, or add a row beside it, so the down runs with a live dobby record under the run's parent and a running batten record, as the dobby's CloseParked call meets them. Assert that the session ends once the mark is committed. Unverified: whether a dependency-pending board entry is needed in the fixture, since CloseParked itself does not read Pending."
  - id: F9
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/beamcli/dobbydeps.go#passArgs
    summary: "The tier2 criterion \"a resume reopens the session\" has no test. The change description puts it under \"To check by hand\" because spawnPass refuses to spawn under test, so the reopen rests only on TestPassArgs."
    fix: "Two choices for the parent. Build a tier2 test that runs `lym batten run <slug> --resume-parked` through the lymbin binary against a parked pair with the dobby state naming the run, then asserts the pair's reed session is live. Or record a `No test seam` entry for this criterion, naming that the dobby's pass spawn is refused under test."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedcli/up.go#downCmd
    summary: The `lym reed down` help text lists the cases the down acts on (a pause, a done entry, a finished Finalize with batten gone, a run not running) and omits the new pass for a parked run judged from its committed park mark with no live batten.
    fix: "In downCmd's Long text, add the parked case to the sentence \"It does so when a pause covers the pair, ...\", for example: \"when the run is parked at a dependency wait row, read from its committed park mark, and batten is no longer running\". Word it to match F1's and F3's conditions."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/parked.go:220
    summary: "Resumes is incremented and Closed cleared before ResumePass is called, so a spawn that fails still spends the cap. Three spawn failures stop resuming and post a notice saying the run was \"resumed 3 times ... with the park mark still committed\", which never happened."
    fix: "Call d.deps.ResumePass first. On a spawn error, call passExited and continue without touching the park memory. Only on success call updatePark (Resumes+1, Closed false), count the slot and record the flight."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pairteardown/teardown.go:257
    summary: The parked seam calls the full ReadRun, with owners, identity, owed pushes, the origin code tip and the parent-holds reads, only to learn the park mark. Any of those read errors now fails `lym reed down` for a run that is not parked and would have passed quiet before this change.
    fix: "Build the parked seam on the park mark alone. For a pair here, read CommittedParkMark of the task worktree's location (as hubRunReader's parkedHere does) and treat a non-empty mark as parked. Read the full ReadRun and runfsm.Judge only when that read is non-empty, so a state that outranks Parked (paused, cancelling, landed) still reads first. A run with no mark then never reaches ReadRun's other reads."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/passes.go:90
    summary: The RunView.NoSlot field doc still defines NoSlot as only a pawl run whose landing hold does not stand, though DobbyRuns now also sets it for a parked run with a dependency pending. startReady's doc (starts.go:90-106) lists the count's exemptions without the parked run awaiting resume that slotsTaken now leaves out.
    fix: "Extend the NoSlot field doc with the parked run whose entry has a dependency pending. In startReady's doc comment, add a line saying the count also leaves out a parked run awaiting its resume."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:76
    summary: "The Merge danger's blast radius, \"dobby\", names less than the diff can break. The diff also changes pairteardown's session-down check, which every `lym reed down` and `lym beam down --all` runs, so a defect there reaches hand downs outside the dobby."
    fix: "Change the `**Blast radius:**` line to the single word `runs`."
---

### [BLOCKING] The dobby's close of a parked run is always refused

**Location:** `internal/pairteardown/skip.go#settledForSessionDown`

**Issue:** `CloseParked` is wired to `reedcli.DownWorktree`, which calls `EndBeforeSessionDown`.
`settledForSessionDown` returns false as soon as `battenAlive` is true, before it reaches the new parked check.
`registeredBattenAlive` (`internal/pairteardown/teardown.go:833-857`) reads a run as alive when batten's status is running and a live dobby record stands under its parent.
A parked run's shed state stays running, and the caller is that very dobby, so every close is refused with `ErrRunRunning`.
D6's close of a parked run's processes, session and window therefore never happens; `closeParked` retries on every tick.
The tier2 test registers no dobby record, so it never meets this path.

### [BLOCKING] The resume-cap notice warns on every tick

**Location:** `internal/dobbyengine/parked.go:252`

**Issue:** When a post of the resume-cap notice fails, `noticeParkResumeCap` logs `logger.Warn`, and the next tick tries again and warns again.
PATTERN-child-processes' Log levels rule says a failure that repeats each tick warns once per episode.
The record-failure `Warn` repeats the same way.

### [MEDIUM] A hand reed down ends a resumed parked run's live driver

**Location:** `internal/pairteardown/skip.go#settledForSessionDown`

**Issue:** The parked check returns before `t.quiet`.
From a resume until the committed clear of the mark, the run still reads parked while its Go driver works.
A hand `lym reed down` with no pause then ends that driver, and the check never reads whether a dependency is pending.
The new row `ParkedRunWithALiveDriverStrandWaitsThenEnds` and the integration test's header pin this behaviour.

### [MEDIUM] The dobby closes a resuming run whose dependency turns pending

**Location:** `internal/dobbyengine/parked.go:150`

**Issue:** `resuming` counts `ChildDriverLockHeld`, but the close guard does not check it.
A resume clears `Closed`.
If the dependency reads pending again while the child driver still works, the next tick closes the run mid-row.
Until F1 is fixed, the close instead waits on the run lock inside the tick.

### [MEDIUM] The orch's hub-cap and paused-parked corrections are not built

**Location:** `internal/dobbyengine/parked.go#resumeParkedRuns`

**Issue:** The board entry's sections "Hub cap" and "Paused parked runs", both orch and dated 2026-11-30, are not in the decision record.
`HubSlots` (`internal/battencli/dobbyreads.go:130-175`) still counts a parked run, and `resumeParkedRuns` checks no hub cap; the change description says it left `beam.hub_max_runs` unchanged on purpose.
A parked run with a pause intent reads `Paused` above `Parked` (`internal/runfsm/state.go`), so `resumeParkedRuns` skips it on `Reason != ReasonParked`, and the board says `lym tender resume` refuses it.
Whether these corrections bind the run is the parent's call.

### [MEDIUM] DobbyRuns' parked readings are untested

**Location:** `internal/battencli/dobbyreads.go:336`

**Issue:** No test reaches `DependencyPending`, the parked `NoSlot` or `ChildDriverLockHeld` as `DobbyRuns` sets them.
The engine tests set them by hand.
The acceptance criterion about a dependency added to `depends_on` after Ahead-Check is therefore not pinned against the real reading.

### [MEDIUM] Branches of parked.go and the severe skip have no row

**Location:** `internal/dobbyengine/parked_test.go#TestParkedRuns`

**Issue:** The following branches have no row:

- the close guards for a pass in flight and a cancel under way;
- the memory drop when a run reads unparked;
- the catch-up and owned-elsewhere gates on resume;
- the failed resume spawn;
- the retried cap notice;
- `severeHalts`' parked skip.

Removing any of them leaves every test green.

### [MEDIUM] No tier2 test drives the dobby's close of a parked run

**Location:** `internal/loomcli/integration_parkedreeddown_test.go#TestIntegrationParkedReedDown_ClosesTheSessionOnlyOnceTheMarkIsCommitted`

**Issue:** The tier2 crash-after-commit criterion needs the next pass to close the session.
The only tier2 test calls `DownWorktree` by hand with no dobby record, which is the exact condition under which F1 hides.

### [MEDIUM] The resume's session reopen has no test

**Location:** `internal/beamcli/dobbydeps.go#passArgs`

**Issue:** The criterion "a resume reopens the session" is left to a hand check, because the pass spawn is refused under test.
Either a tier2 test through the built binary or a parent's `No test seam` record is needed.

### [MEDIUM] The reed down help omits the parked pass

**Location:** `internal/reedcli/up.go#downCmd`

**Issue:** The operator-facing help lists the cases the down acts on without the parked run that the diff now lets through.

### [LOW] A failed resume spawn spends the cap

**Location:** `internal/dobbyengine/parked.go:220`

**Issue:** The resume count rises before the spawn.
So spawn failures alone reach the cap, and the cap notice then claims resumes that never ran.

### [LOW] The parked seam reads the whole run for one mark

**Location:** `internal/pairteardown/teardown.go:257`

**Issue:** The new seam calls `ReadRun` and so runs every one of its reads.
A failure of any of them now fails `lym reed down` for a run that is not parked.

### [LOW] NoSlot and startReady docs are stale

**Location:** `internal/dobbyengine/passes.go:90`

**Issue:** Both docs still describe the slot exemptions as they stood before the parked cases.

### [LOW] The blast radius understates the diff

**Location:** `_lym/landing/summary.md:76`

**Issue:** The diff changes the session-down check behind `lym reed down` and `lym beam down --all`, which reaches beyond the dobby.

## Rejected

- code-correctness F6, that NoSlot is set for a pending parked run even while a resume of it is in flight: D6 gives a parked run with a dependency pending no slot, and gives the in-flight slot only to a run with nothing pending, so the code follows the record.
- code-tests NIT on `BuildView`'s slot count with no flights: it is a one-line closure whose behaviour `slotsTaken`'s rows cover through the driver locks; no separate row is warranted.
- code-scope finding 2, framed as unrequested scope: kept as the design finding F3, since admitting the parked run in the session-down check is the close mechanism G3 asks for, and the defect is its missing driver and pending reads.
