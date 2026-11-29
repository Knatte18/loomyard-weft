---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/driverresume.go:109
    summary: The parked-driver resume refused by a covering pause (shuttleengine.PausedError on the pane send) still writes a refusal with no kind from start.go:426 and resume.go:192, so batten's childSpawnError never marks it RefusalPause and the failed Run-Shed stop it leaves is not handed back at the lift.
    fix: "In internal/loomcli/driverresume.go, make the pause branch's returned error also wrap sendErr, which wraps shuttleengine.ErrPaused, without changing its text: declare a small unexported error type in driverresume.go whose Error() returns the current message and whose Unwrap() []error returns the pauserecord.CoveredError value and sendErr. Then in internal/loomcli/start.go at the resumeParkedDriver error branch (around line 420-427) add, before the plain output.Err, `if errors.Is(err, shuttleengine.ErrPaused) { clihelp.SetExit(ctx, output.ErrFields(out, err.Error(), map[string]any{\"kind\": shedrun.StartPausedKind})); return false, false, false }`, and in internal/loomcli/resume.go after the ErrSessionBusy check (around line 188-193) add `if errors.Is(err, shuttleengine.ErrPaused) { refuse(resumeRefusal{message: err.Error(), kind: shedrun.StartPausedKind}); return }`. Add a row to the existing start and resume tests whose fake driver sender returns a *shuttleengine.PausedError, asserting the envelope kind is shedrun.StartPausedKind. Unverified: whether the fake driver sender in the loomcli test harness can return a PausedError; read its SendDriver seam before writing the row."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyruns_integration_test.go:183
    summary: No test pins the read of the status field refusal into RunView.PauseRefusal in DobbyRuns (internal/battencli/dobbyreads.go:248); the dobbyengine tests set PauseRefusal on the fake directly, so a wrong comparison there leaves every pause-refused run unresumed with no test failing.
    fix: "In internal/battencli/dobbyruns_integration_test.go, add a pauseRefusal bool to the reading struct and set it from views[0].PauseRefusal where got is built (line 183-186). Add two rows to that table: one whose status is a failed batten status carrying `\"refusal\":\"pause\"` with want.pauseRefusal true, and one with the same failed status and no refusal key with want.pauseRefusal false. Fill each row's other want fields from the status the row writes, as the neighbouring rows do."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The Merge danger section calls the door two-way and the blast radius dobby, but the diff adds the status.json field refusal, which every shed run writes and other binaries read, and internal/state keeps that key untouched when an older binary rewrites the status, so after a rollback a stale refusal: pause can sit beside a later unrelated failure; it also changes the start and resume refusal envelopes batten reads."
    fix: "In _lym/landing/summary.md under ## Merge danger, set the line to `**Door:** one-way` and the blast radius line to `**Blast radius:** shed`, and add one sentence under the section's lines naming why: the new `refusal` status field and the `paused` envelope kind are read across builds, and an older build keeps a stale `refusal` it does not know."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/pauselift.go#handedBackByPause
    summary: "handedBackByPause's doc names only a paused stop as accepted, but its default arm returns true for every state other than awaiting, failed and blocked, so a cancelled stop (shedengine.StateCancelled) also counts as a hand-back."
    fix: "In internal/dobbyengine/pauselift.go, rewrite handedBackByPause's switch as `case runStatePaused: return true`, `case runStateFailed, runStateBlocked: return run.PauseRefusal`, and `return false` after the switch, dropping the awaiting arm. runStatePaused is already declared in internal/dobbyengine/passes.go. Add an `ACancelledRunWhileCovered` row to TestDrivePasses_PauseLiftLeavesAlone that calls haltRun(h, \"cancelled\") after coverRun."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/pauselift.go#nextPauseEpisode
    summary: A HandBack already stored in the dobby state record by an earlier build, such as an awaiting stop or an unmarked failure, is still resumed at the next lift, since the uncovered branch keeps it without asking handedBackByPause.
    fix: "In internal/dobbyengine/pauselift.go nextPauseEpisode's `if !run.Covered` block, extend the drop condition to `if episode.Held || episode.HandBack == nil || !sameStop(stop, episode.HandBack) || !handedBackByPause(run) {` so a stored hand-back the run still stands at is dropped when the rule refuses it. Add a TestDrivePasses_PauseLiftLeavesAlone row that seeds the state record with a lifted-pending episode whose HandBack is the run's awaiting stop, then lifts."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shedengine/refusal_test.go#TestStep_PersistsTheRefusalKindUntilTheNextWrite
    summary: The diff makes Goto, Relaunch and WriteFailedStop clear the refusal field (goto.go:138, goto.go:280, failedstop.go:90), and no test fails if any of those clears is dropped.
    fix: "In internal/shedengine/refusal_test.go, add a table test that seeds a status carrying Refusal \"pause\" (a failed status for Goto and Relaunch, a running one for WriteFailedStop), runs each of Goto, Relaunch and WriteFailedStop through its request type, and asserts the persisted Refusal is empty."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1180
    summary: The overview lists the refusal kinds of lym loom start and resume (driver_not_parked, merge_in_progress) but not the new paused kind both verbs now emit.
    fix: "In docs/overview.md after the `merge_in_progress` sentence (around line 1184), add one sentence: `start` and `resume` refuse a run a live pause covers with the retryable kind `paused`, which batten records as a stop the pause caused."
---

### [MEDIUM] A second pause refusal route on the child start carries no kind

**Location:** `internal/loomcli/driverresume.go:109`, emitted at `internal/loomcli/start.go:426` and `internal/loomcli/resume.go:192`
**Issue:** The board entry asks that a failed or blocked stop count as a hand-back only when batten raised it as a pause refusal.
The diff marks the refusal `refuseRestart` writes, but `resumeParkedDriver` has its own pause refusal: a pane send that a covering pause refuses returns `pauserecord.CoveredError` text.
Both `start.go` and `resume.go` write that through `output.Err`, so the envelope has no kind.
Batten's child start reaches this branch whenever the child's driver is parked: it is the same race the diff does mark, where a pause lands between the coverage read and the send.
That refusal leaves an unmarked failed Run-Shed stop, which the lift now leaves stopped.
The returned error no longer wraps the `PausedError`, so the callers cannot tell it apart today without matching text.

### [MEDIUM] DobbyRuns' read of the refusal field is untested

**Location:** `internal/battencli/dobbyruns_integration_test.go:183`
**Issue:** `dobbyreads.go:248` is the one place the persisted mark becomes `RunView.PauseRefusal`.
Each test of the hand-back rule sets `PauseRefusal` on the fake view itself, and the `DobbyRuns` table never reads the field.
That leaves the link between batten's status and the dobby's rule unpinned.

### [MEDIUM] The Merge danger door and blast radius understate the change

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The rubric makes a `two-way` call a finding when the diff changes a record format another binary reads.
The diff adds `refusal` to every shed status file and a `paused` kind to the start and resume envelopes that batten parses.
`internal/state` keeps a key it does not know when it rewrites a record.
So after a rollback, an older build writes later failures over a status that still says `refusal: pause`, and a newer dobby reads them as pause refusals.
The change also reaches every shed run's status writes, not the dobby alone.

### [LOW] handedBackByPause accepts every unnamed state

**Location:** `internal/dobbyengine/pauselift.go#handedBackByPause`
**Issue:** The doc comment and the package doc say a paused stop is the one unmarked stop the pause hands back.
The code's default arm also accepts `cancelled`, and it would accept any state added later.
The rule then rests on `liftResumable` refusing such runs downstream.

### [LOW] A hand-back stored by an earlier build skips the new rule

**Location:** `internal/dobbyengine/pauselift.go#nextPauseEpisode`
**Issue:** The state record persists across a deploy.
An episode an earlier build stored with an awaiting or unmarked failed `HandBack` is resumed at its lift, because the uncovered branch checks only that the run still stands at it.
The fix needs no record change: the run's current view holds the state and the mark.

### [LOW] The new clears of the refusal field have no test

**Location:** `internal/shedengine/refusal_test.go#TestStep_PersistsTheRefusalKindUntilTheNextWrite`
**Issue:** The shedengine package doc and the `Status.Refusal` doc claim every write other than the failed one clears the field.
Only `persistMarked`'s clear is tested, and the three other clears the diff adds could each be dropped with no test failing.

### [LOW] The overview omits the paused kind

**Location:** `docs/overview.md:1180`
**Issue:** The overview lists the start and resume refusal kinds by name.
The diff adds a third kind to both verbs and leaves the list as it was.

## Rejected

- code-correctness F3, `FinishCancel` leaving `refusal` on a cancelled status: the `Transient` field is documented the same way and `FinishCancel` leaves it the same way, the dobby reads the mark only on failed or blocked states, and a cancelled run is never rewritten failed. The doc follows the field's established convention, and the stale key changes nothing.
- code-scope: no findings reported, and no change in the diff lacks a trace to the entry's goal points.
- Land's `pause honoured` block: checked and not a gap. It honours batten's own `pause_requested` flag (`internal/battenshed/land.go:331-339`), not a `lym tender pause`, so it is no stop the covering pause caused.
- The case `summary.md` lists under `To check by hand`, a session open refused under the pause inside the child: batten's status stays running at Run-Shed and makes no stop, so the dobby has nothing to hand back. That reading holds.

## Focus departures

- Focus entry 5 asks how an older binary reads or rewrites a status carrying `refusal`. I answered from `pattern/PATTERN-tolerant-records.md`, which states that `internal/state` keeps unknown keys on a rewrite. I did not build an older binary to drive the rollback; F3 rests on that documented rule.
