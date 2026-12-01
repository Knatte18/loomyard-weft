---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/driftengine/spawn.go#awaitStart
    summary: "lym drift capture, which the orch runs, now blocks with no bound while its capture child sits in the gate-slot queue, and PATTERN-daemon-wakeups requires a wait an agent blocks on to take its cap from the keep-warm resolver"
    fix: "Add a SpawnRequest field QueueCap time.Duration in internal/driftengine/spawn.go, documented as the longest a start waits for a child that stays queued for a gate slot, zero for no cap. In awaitStart, sum the queued waits. Once the sum reaches a non-zero QueueCap and the child is still queued, return a new startEnd value, startQueued. StartCapture returns the child's pid on startQueued without ending the child, together with a result or error the caller can tell apart from a miss. In internal/driftcli/cli.go startMainCapture, set QueueCap from shuttleengines.KeepWarm(fabricengine.ConfigDirs(w.location), os.Getenv(agentname.StrandNameEnv)).Cap, the way internal/loomcli/parkwait.go:56 parkWaitCap does, and log a Fallback at Debug. On startQueued, startMainCapture answers that the child waits for a gate slot, with the way forward that lym drift status shows when its capture runs. Leave QueueCap zero in internal/loomcli/driftwiring.go captureSpawnRequest, since the Drift-Baseline row runs in the driver and not in an agent's call. In pattern/PATTERN-daemon-wakeups.md, extend the spawn.go bullet to say the drift capture verb's wait ends at the caller's keep-warm cap. Add a spawn_test row: a child that stays queued past QueueCap returns its pid with no end and one start. Unverified: that internal/driftcli may import internal/shuttleengines and internal/agentname without an import cycle; that startMainCapture's read of the capture record after StartCapture accepts a missing record; and that no agent's call blocks on the Drift-Baseline row's start."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/spawn.go#awaitStart
    summary: The queue is read only when the start window expires, so a child that queued for most of the window and left just before expiry is ended, though the doc says the window runs only while no wait record names the child
    fix: "In awaitStart, while queueWait is 0, also call req.queuedForSlot(child.pid) on each poll tick, after recorded() returns false. When it reports true, enter the queued state at once: set queueWait to req.nextQueueWait(0), stop and drain the window timer, reset it to queueWait, and leave poll nil. The existing case queueWait > 0 then restarts RecordWait once the child leaves the queue. This adds one ReadWaits per Poll tick only inside the RecordWait window, which is a bounded wait and outside the daemon-wakeups rule. Add a spawn_test row: the child writes its wait record at spawn and removes it after half of RecordWait, without writing the running record. It then writes the running record after another 0.8 RecordWait, so the record lands past the first window but inside the restarted one. StartCapture must return the pid with 1 start and 0 ends."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/driftengine/spawn_test.go#TestStartCapture
    summary: "No test reaches the window restart after the child leaves the queue, the queue wait's doubling to its ceiling, or an unreadable wait record; the queued subtest writes the running record together with removing the wait record, so the restart branch is reached only by a race"
    fix: "In internal/driftengine/spawn_test.go TestStartCapture, change the queued subtest's release goroutine so it removes the wait record first and writes the running record only after a second signal. The second signal fires once the test sees a RecordWait expiry with no record, for example by sending it from a test-only Poll that counts ticks. That deterministically reaches the queueWait > 0 branch and pins 1 start and 0 ends. Add a table test of nextQueueWait over literal inputs and wants: 0 with queueWaitBase unset gives 1s, 1s gives 2s, 16s gives 30s, 30s gives 30s. Add a row where WaitDir holds the child's valid record and one file named wait-bad.yaml holding invalid YAML. Its want follows F7's fix: the child is waited for, not ended."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:72
    summary: "The status spec still says a Stuck entry's stuck_cause is gate-attempts or session-timeout, but the diff adds a third value, gate-parent, which the status history now records and the driver reads"
    fix: "In contracts/specs/loom-status-spec.md line 72, change the comment to read that a Stuck entry whose producer named a cause carries \"stuck_cause\": \"gate-attempts\", \"gate-parent\" or \"session-timeout\". Leave the rest of the line and the next line unchanged."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-shed-driver.md:21
    summary: The shed-driver background still says the rule table settles a Stuck after a row's gate attempts ran out within the settlement bound, but a gate-parent Stuck is now always handed back and classed run-question
    fix: "In pattern/PATTERN-shed-driver.md, after the paragraph at lines 21-24 that names the stops the rule table settles within its bound, add one line: a Stuck after the gate attempts ran out on an entry only the run's parent settles, named by the gate-parent cause, is always handed back as the parent's run question."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/spawn.go#StartCapture
    summary: A child that records its start between the window's last capture read and the end's SIGTERM is killed mid-capture, and a fresh child then starts a second capture, because nothing reads the capture record again after the end
    fix: "In StartCapture, after req.endChildren() returns nil on a miss, call ReadCapture(req.Paths). When it is found and rec.Pid equals child.pid, return startFailure(req, childLog, missed + \", and was ended after it recorded its start\") with no fresh start. A second capture must not run over a baseline the first one may already have moved. Add a spawn_test row whose end func writes the running record for os.Getpid() before it returns nil: StartCapture must return that error after 1 start and 1 end."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/spawn.go#queuedForSlot
    summary: gateslot.ReadWaits fails the whole directory on one unparseable record, so one stale or corrupt wait file from another waiter makes a validly queued child read as not queued, and it is ended at expiry
    fix: "Give queuedForSlot a second parameter, previous bool, the answer of the last check. On a ReadWaits error, log the Warn as now and return previous instead of false. A transient or foreign bad file then keeps a queued child queued, and a child never seen queued still runs out its window. Pass queueWait > 0 from awaitStart's callers. Update the doc line \"An unreadable record reads as no queue\" to say it keeps the last answer. The row F3 asks for pins this."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/spawn.go#endChildren
    summary: endChildren ends every capture child registered under the worktree owner, so a miss in one start also ends a healthy queued or capturing child that a concurrent start, such as lym drift capture beside the Drift-Baseline row, registered
    fix: "End only the missed child: replace runproc.EndRole(r.RunProcDir, r.Owner, runproc.RoleCapture, os.Getpid()) with an end of child.pid alone and the processes below it. Pass child.pid to endChildren and to the end seam. Use the start time the runproc record carries; ChildRecord sets it from proc.StartTime. Unverified: whether runproc offers an end of one registered record by pid, with its descendants and its record's removal. runproc.EndProcess serves only an unregistered pid. If none exists, add one to internal/runproc/end.go beside EndRole, built on the same ender, so the end stays inside runproc as PATTERN-child-processes asks."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/lymsettle_test.go:73
    summary: No test asserts that a blocked gate-parent stop is classed run-question by classOf, and the settle records read that class
    fix: "In internal/sheddriver/lymsettle_test.go, add a row beside the gate-attempts row at line 106 whose halt entry names shedengine.StuckGateParent, with wantClass stopclass.ClassRunQuestion. The table's assertion that the stop was settled by a Go rule may not fit a hand-back. Unverified: the table's loop at line 136 asserts SettlerGoRule; if a hand-back records no such settle, put the row in the test that reads a hand-back's recorded class instead, or call classOf directly with a blocked stop, driveDecision{Action: driveActionHandBack} and driveFacts{StuckCause: shedengine.StuckGateParent}, and want stopclass.ClassRunQuestion."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/driftwiring_test.go:27
    summary: Nothing pins that the Drift-Baseline row's spawn request carries the worktree's gate wait directory, and an empty WaitDir silently turns the queue wait off
    fix: "In internal/loomcli/driftwiring_test.go, in the test that builds loomcli.CaptureSpawnRequest at line 27, assert that request.WaitDir equals filepath.Join(location.AnchorPath(), \".lym\", \"gate\"). Use the literal directory names; unverified: the literal name of gateslot's gateDirName, which the fixer reads in internal/gateslot."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/driftengine/spawn_test.go:352
    summary: The queued subtest waits out a fixed 100ms of real time to show that StartCapture has not returned, so whether it reaches the queued path at all depends on timing
    fix: "Replace the time.After(100 * time.Millisecond) wait with a signal: have the spawned child's goroutine release the record only after it has seen a set number of queue checks. Count them by wrapping the fixture's WaitDir reads, or through a test-only hook on queuedForSlot in the request, such as an unexported func field. The subtest then asserts that StartCapture has not returned once that count is reached, with no wall-clock wait."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/driftengine/spawn_test.go#TestStartCapture
    summary: No test covers a spawn error on the fresh start that follows a missed window, where StartCapture returns the start error after it ended the first child
    fix: "Add a TestStartCapture row whose onSpawn returns an open exit channel and nil on the first spawn, and errors.New(\"no fork\") on the second. RecordWait is 30ms. Want: an error containing \"drift: start the capture child: no fork\", 2 starts and 1 end."
---

Review range: `git diff 12d67a1edc7241a03526fe2c43f56d4b858bf56a..HEAD`, five commits, read through the per-package diff pieces.
The answer key is the decision record alone; its `## Goal` holds three imported issues and no `Added after Discussion` entries.

All three goal points are built.
The judge, the Loosened-Check fragment and the code-review rubric say the same thing about a renamed or split successor in the same file.
The `carried_by` rule for a carrier in another file and the trailer for a real loosening both stand.
The `gate-parent` cause hands an exhausted Darn-Write drift gate back with the run blocked, where `admitAmend` admits the amendment.
A non-drift entry, and every other producer, keep `gate-attempts`.
The two `Root-Cause:` trailers name the defects their diffs remove, and no assertion in the range is loosened.

### [BLOCKING] The drift capture verb's queued wait has no keep-warm cap

**Location:** `internal/driftengine/spawn.go#awaitStart`, reached from `internal/driftcli/cli.go:204`

**Issue:** `capture` carries the operator audience, which `internal/clihelp/annotations.go:26` defines as a command the operator, or the orch acting for them, runs by hand.
`startFailure`'s way forward tells the parent to run it again.
While the child stays queued, `awaitStart` doubles its check to thirty seconds with no end.
`pattern/PATTERN-daemon-wakeups.md` opens with the rule that a wait an agent blocks on takes its cap from the keep-warm resolver.
The diff lists the loop as an unbounded wait but gives the verb no cap.

### [MEDIUM] The start window does not pause for a queue the child leaves before expiry

**Location:** `internal/driftengine/spawn.go#awaitStart`

**Issue:** The queue is read only in the `window.C` case.
Take a child queued from t=1s to t=29s with RecordWait at 30s: at t=30s it is neither recorded nor queued, `queueWait` is 0, and the result is `startMissed`.
It is still doing its lock retry, up to `captureLockRetry`, and `Check` before it writes the record, so a healthy child is ended.
That reproduces the issue's halt on a narrower timing and contradicts the doc line that the window runs only while no wait record names the child.

### [MEDIUM] The queue wait's restart, backoff and unreadable-record paths have no test

**Location:** `internal/driftengine/spawn_test.go#TestStartCapture`

**Issue:** The queued subtest removes the wait record and writes the running record in one goroutine, so the next expiry returns through `recorded()` and never reaches `case queueWait > 0`.
`nextQueueWait`'s doubling and ceiling and `queuedForSlot`'s error branch have no row either.

### [MEDIUM] The status spec omits the new stuck_cause value

**Location:** `contracts/specs/loom-status-spec.md:72`

**Issue:** The spec lists the `stuck_cause` values as `gate-attempts` or `session-timeout`; `StuckGateParent` adds `gate-parent` to the status history.

### [LOW] The shed-driver background still names every exhausted gate as table-settled

**Location:** `pattern/PATTERN-shed-driver.md:21`

**Issue:** Lines 21-23 say a Stuck after a row's gate attempts ran out is settled within the bound; a `gate-parent` Stuck is now always handed back.

### [LOW] An end that races the child's start record starts a second capture

**Location:** `internal/driftengine/spawn.go#StartCapture`

**Issue:** The child keeps running through the end's SIGTERM grace, so it may record its start and back up the baseline before it dies, and a fresh child then runs another capture.

### [LOW] One bad wait file hides a queued child

**Location:** `internal/driftengine/spawn.go#queuedForSlot`

**Issue:** `gateslot.ReadWaits` returns an error for the whole directory on one unparseable record, and `queuedForSlot` reads that as no queue.

### [LOW] A miss ends a concurrent start's capture child

**Location:** `internal/driftengine/spawn.go#endChildren`

**Issue:** `runproc.EndRole` for `RoleCapture` under the owner reaches every capture child of the worktree, and `ProbeLock` at entry does not exclude another start's child that is queued without the lock.

### [LOW] The run-question class of a gate-parent stop is untested

**Location:** `internal/sheddriver/lymsettle_test.go:73`

**Issue:** `classOf`'s new case has no row; the settle tests assert classes only for other causes.

### [LOW] The Drift-Baseline spawn request's WaitDir is unpinned

**Location:** `internal/loomcli/driftwiring_test.go:27`

**Issue:** The existing test of `CaptureSpawnRequest` asserts the anchor and owner but not `WaitDir`.

### [LOW] The queued subtest waits out real time

**Location:** `internal/driftengine/spawn_test.go:352`

**Issue:** `time.After(100 * time.Millisecond)` stands in for a signal that the start reached its queued state.

### [LOW] A failed fresh start after a miss is untested

**Location:** `internal/driftengine/spawn_test.go#TestStartCapture`

**Issue:** No row makes the second spawn fail after the first child was ended.

## Rejected

- The change description's `two-way` door: `gate-parent` is a new value of an existing key. A binary without it reads the entry as naming no cause, and its rule table hands the stop to the tackler or the arbiter, so a revert is safe.
- A missing `Root-Cause:` trailer on 01ce848a2, the judge commit: the rubric's rule fires only when no commit of the range carries one, and two do.
- A producer built without `ParentSettlesGates` keeping `gate-attempts`: the existing `gate-attempts` rows already pin an entry outside the parent list, so a row for an empty list adds no coverage.
