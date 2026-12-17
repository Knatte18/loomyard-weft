---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shedadapters/multillm.go#mapOutcome
    summary: "An uncleared stall now ends api-error, which the seat-table, burler and Webster producers read as an unrecognized outcome, so the row halts as a plain failure and not as the transient-stop the board entry asks for."
    fix: "Carry the stall on the Result and map it in each producer. (1) internal/shuttleengine/apierrorretry.go endOnAPIError: on an OutcomeAPIError end whose run.apiErrors.rejected is false, set result.DeathCause = SessionCauseAPIError beside result.APIError; leave it empty for a rejected model, which no retry mends. Update the DeathCause comment in run.go and the DeathCause lines in doc.go. The strand broker already carries APIError and DeathCause. (2) internal/shedadapters/multillm.go: in mapOutcome and writerExit, map OutcomeAPIError with that DeathCause to an error wrapping diedError(result), which already yields ErrAgentDiedOnAPIError with the text; keep the default branch for a rejected model. (3) internal/burlerengine/engine.go Half and handoff.go halfOf: add and fill APIError and DeathCause. In internal/shedadapters/burlerreview.go and burlerfix.go, send an OutcomeAPIError half with that DeathCause through the died/timeout branch, fresh and resumed, and wrap shuttleengine.ErrAgentDiedOnAPIError in the two-in-a-row error when the last attempt ended so. (4) internal/websterengine/runlevel.go: give OutcomeAPIError with that DeathCause its own case, returning an error that wraps shuttleengine.ErrAgentDiedOnAPIError, names Result.APIError and ends with masterRerunWayForward. shedtransient.Class already maps that sentinel to TransientAgentAPIError. Add each case as a row in the producer's existing outcome table test, and assert DeathCause in TestWait_APIErrorRetry for a stall end and a rejected-model end."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/apierrorretry.go#retryAPIError
    summary: "A turn start does not clear stallResentAt, so a session the re-send revived is ended at its next API error however long it worked in between, with no bound and no re-send."
    fix: "In the SessionSignalAPIErrorTurnEnd case of retryAPIError, before watch.pending is set, zero watch.stallResentAt when watch.pending is false, stallResentAt is non-zero and run.clock.Now().Sub(watch.stallResentAt) is at least apiErrorStallBound. A false pending there means a turn start was read after the re-send, so the error opens a new stall with its own bound and re-send. A re-sent turn that fails inside the bound still ends the run. State the rule in the stallResentAt field comment, the boundAPIErrorStall comment and the Spec.APIErrorRetries comment. Add one row to TestWait_APIErrorRetry where the re-sent turn runs past the bound before an API error, and a second re-send follows. The react helper appends all its lines at once today, so the row needs a later append, for example through multiStepClock."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/apierrorretry.go#boundAPIErrorStall
    summary: "A stall whose re-send never delivers has no bound: stallResentAt stays zero while each send fails, so the end branch is unreachable and the run stands until its deadline."
    fix: "In boundAPIErrorStall's send-failure branch, end the run through endOnAPIError(outcome, ...) once the stall has stood 2*apiErrorStallBound since watch.readAt with no re-send delivered; before that, keep logging and retrying as now. Update the function comment, whose last line says a failed send is only tried again. Extend the failing-send coverage with one TestWait_APIErrorRetry row at zero retries whose sends always fail, expecting OutcomeAPIError. The test asserts that failSends reaches 0, so that row needs its own setting for an endless failure."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shuttleengine/apierrorretry.go#boundAPIErrorStall
    summary: "The stall bound counts paused time and machine sleep, so a run re-sent just before a pause or a suspend ends on the first tick after it, though the run deadline excludes both."
    fix: "Measure both bounds in awake, unpaused time. observePause runs first on every tick and leaves the cumulative excluded time in run.deadlineExcluded. Store that value beside watch.readAt and beside watch.stallResentAt when each is set, and subtract run.deadlineExcluded minus the stored value from each elapsed time in boundAPIErrorStall. That also leaves out usage-limit and gate waits, in which the session does not stand stalled on this error. Name awake, unpaused time in the apiErrorStallBound comment. Add one TestWait_APIErrorRetry row at zero retries where a pause longer than the bound covers the run after the re-send, and the run ends only once the rest of the bound has passed. The existing covered flag lifts its pause after one tick, so the row needs a longer pause."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/apierrorretry.go#retryAPIError
    summary: "The usage limit is read once, when the hook line is parsed, so a transcript entry that lands later leaves limited false and a usage-limited session is re-sent and can be ended."
    fix: "Replace the limited bool of apiErrorWatch with the pending turn end's raw line, set from signal.Raw. In boundAPIErrorStall, ask run.usageLimited(&heldTurnEnd{raw: watch.raw}) only when a bound has passed and the run is about to re-send or end, and return without acting when it answers true. That also spares the transcript read on ticks inside the bound. The late transcript write is stated by waitshadow.go's sessionShadow comment; it was not reproduced in this review. The existing usage-limit row of TestWait_APIErrorRetry covers the moved reading."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/apierrorretry.go#retryAPIError
    summary: "With no APIErrorRetries, an ungated run whose output files all exist waits ten minutes and is then told to carry on, against the Spec comment that re-sends apply only while an output file is missing."
    fix: "In the APIErrorRetries <= 0 branch of retryAPIError, end the run at once through run.endOnAPIError when outcome is OutcomeDone and len(run.gate) is 0. Keep a gated run under the stall bound, since its files may be left from an earlier arrival while the writer reworks, and say so in the retryAPIError comment and the Spec.APIErrorRetries comment. Add one TestWait_APIErrorRetry row at zero retries with outputFirst set, expecting OutcomeDone and no typed line."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/shedadapters/bouncer.go:2377
    summary: "A bouncer judge that ends api-error falls to degrade and spends one of the row's bounces, though the died branch above it exists so a judge that judged nothing spends none."
    fix: "In the judge's outcome handling, take the OutcomeDied branch for OutcomeAPIError too. In internal/shedadapters/bouncerdied.go, make judgeDiedError wrap diedError(result) in place of the bare shuttleengine.ErrAgentDied, so a stall end marked by F1's DeathCause reads as a transient agent-api-error and a rejected model reads as a plain death. Extend the judge's existing died case with an api-error row."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:896
    summary: "The overview lists the ways a run ends api-error and says any other turn end never ends a run, which the zero-retries stall bound makes false."
    fix: "After the sentence on APIErrorRetries in docs/overview.md, add that a spec without it re-sends such a turn once after the stall has stood for a fixed bound, then ends the run api-error when the re-send does not clear it, and that a usage-limit stall is left standing. Name no minute count, since the constant holds it."
  - id: F9
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/apierrorretry.go#boundAPIErrorStall
    summary: "The board entry asks for a bound on any idle-stalled session with cause api-error, but a usage-limit stall reads as exactly that and keeps no bound short of the run deadline."
    fix: "Leave the code in place and defer to the run's parent, who picks one of two choices. Accept the exclusion, since the session may carry on by itself at the limit's reset. Or bound it by the limit's reset: Wait starts its usage-limit wait only from a held turn end, and Claude's event parser yields none from a StopFailure line, so that wait never starts from such a stall today and would have to be started from the session signal."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/apierrorretry.go#apiErrorWatch
    summary: "The re-send time lives in memory only, so each new Wait over the same stall starts another ten minutes and types the line again."
    fix: "Add an optional RunState field in internal/shuttleengine/rundir.go holding the events offset of the API-error turn end that was re-sent and the time of the re-send. Write it through run.updateRelaunchRecord where stallResentAt is set, and clear it where stallResentAt is cleared. Seed stallResentAt from it in retryAPIError only when the pending turn end read is that one, so an older stall's time never counts against a new one. Log a failed write at Warn, as recordLoginWatch does."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/apierrorretry.go:77
    summary: "Three comments no longer match the behaviour: the usage-limit line of retryAPIError, the OutcomeAPIError comment, and the reason SettlerAPIErrorRetries gives for judges opting in."
    fix: "In apierrorretry.go, limit the sentence that a usage-limited session is re-sent and handed on like any other API error to a spec that sets APIErrorRetries. In internal/shuttleengine/engine.go, let the OutcomeAPIError comment also cover a run with no re-send limit, whose stall one re-send did not clear. In internal/sheddriver/agentshuttle.go, drop the claims that the session would hold the stop until its deadline and that a re-send for other callers would only delay them, and state that a judge opts in to be re-sent sooner and more than once."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The change description names only the weaver's handling of the new end, and its blast radius names shuttle though the change decides how every row that awaits a session halts."
    fix: "Once F1 is settled, state under Re-send, then end, rather than restart how the seat-table, burler and Webster rows take the end, beside the weaver. In the Merge danger section set the Blast radius line to the one word shed."
---

# Code review, round 1

The activity reading is sound, and the bound does stop the stall the issue describes.
What blocks is where the stall goes next: outside the weaver, its new end is not a transient stop.
The shuttle engine's tier0 tests pass on this tree (1806 passed, 1 skipped).

### [BLOCKING] The new api-error end halts most rows as an unrecognized outcome

**Location:** `internal/shedadapters/multillm.go#mapOutcome`
**Issue:** The board entry asks for a nudge or a restart, or a halt as `transient-stop`.
`boundAPIErrorStall` nudges and then ends `OutcomeAPIError`.
`seatSpec` in `internal/seatengine/prompt.go` sets no `APIErrorRetries`, so every seat-table run can now reach that end on an ordinary server error.
Its callers do not know the outcome.
`mapOutcome` and `writerExit` return an "unrecognized" error.
`burlerreview.go` and `burlerfix.go` do the same without the retry a died attempt gets, and `websterengine/runlevel.go` falls to its default.
None wraps `ErrAgentDiedOnAPIError`, the one sentinel `shedtransient.Class` reads as an API-error stall.
Before this change only a rejected model reached those branches, and for that a plain failure is right.

### [MEDIUM] A revived session is ended at its next API error

**Location:** `internal/shuttleengine/apierrorretry.go#retryAPIError`
**Issue:** An autonomous agent often works for hours in one turn.
When the re-send revives it and a new server error ends that turn, `readAt` lies after `stallResentAt`, so the run ends on the same tick.
The entry asks for a halt when the session stays stalled, and this one recovered.

### [MEDIUM] A re-send that never delivers leaves the stall unbounded

**Location:** `internal/shuttleengine/apierrorretry.go#boundAPIErrorStall`
**Issue:** Text left in the input box holds every send busy.
`stallResentAt` is set only after a delivered send, so the run waits for its deadline, which is the case the change is meant to bound.

### [MEDIUM] The bound counts pauses and machine sleep

**Location:** `internal/shuttleengine/apierrorretry.go#boundAPIErrorStall`
**Issue:** Both elapsed times are plain clock differences, while `observePause` keeps pauses and sleep out of the run deadline.
Take a re-send at minute 10, a pause at minute 12 and a resume two hours later: the first uncovered tick ends the run after two minutes of real standing.
A suspend does the same, and a suspend is a common cause of API errors.

### [MEDIUM] The usage limit is read too early

**Location:** `internal/shuttleengine/apierrorretry.go#retryAPIError`
**Issue:** `TurnEndUsageLimited` reads the transcript, and `waitshadow.go` states that a transcript marker can land after the tick that folded its signal.
A false first answer is never asked again, so a limited session is nudged, and may be ended, against the rule the diff sets itself.

### [MEDIUM] A finished run is told to carry on

**Location:** `internal/shuttleengine/apierrorretry.go#retryAPIError`
**Issue:** The zero-retries branch returns before the check that ends a run whose outputs all exist.
An ungated agent whose closing turn fails after its files are written waits ten minutes and then gets a line asking for more work.

### [MEDIUM] A stalled judge spends a bounce

**Location:** `internal/shedadapters/bouncer.go:2377`
**Issue:** The died branch fails the call as infrastructure, so the round is no bounce.
A judge that ends `api-error` judged nothing either, yet it goes to `degrade`.

### [MEDIUM] The overview's list of api-error ends is out of date

**Location:** `docs/overview.md:896`
**Issue:** The passage names the ends for a spec with `APIErrorRetries`, a rejected model and a skill-load hold, then says any other turn end never ends a run.

### [LOW] A usage-limit stall keeps no bound

**Location:** `internal/shuttleengine/apierrorretry.go#boundAPIErrorStall`
**Issue:** The corpus case `usage-limit-turn-end` reads as `idle-stalled` with cause `api-error`, the state the entry asks to bound.
The change description gives a reason for the exclusion, but no entry in the record accepts it.

### [LOW] A reattach starts the bound over

**Location:** `internal/shuttleengine/apierrorretry.go#apiErrorWatch`
**Issue:** `Wait` builds a fresh watch from the prompt offset, so a replaced waiter re-sends a line already sent.

### [LOW] Three comments describe the old behaviour

**Location:** `internal/shuttleengine/apierrorretry.go:77`
**Issue:** The other two are in `internal/shuttleengine/engine.go` and `internal/sheddriver/agentshuttle.go`.

### [LOW] The change description understates what the new end reaches

**Location:** `_lym/landing/summary.md`
**Issue:** It says ending the run hands the stall to the caller's own handling, and names only the weaver, the one such caller with handling for it.

## Rejected

- `Claude.ParseEvents` still skips the `StopFailure` line (lens code-scope, S2): the entry's stated purpose, that a first-turn API error reaches `ReadAgentActivity`, is met. The change description records the other route with a sound reason: a new event kind would become a held turn end with a parent notice.
- An API error still reads as the run's own after a later turn start with no turn end (focus entry on `activity.go`): that is the field's contract, the newest turn end, and a later turn already read so from the transcript.
- Interactive runs are now nudged and ended: the entry makes no exception for them, and the orchestrator and unawaited sessions never reach `Wait`.
- A session whose failed login is not renewed now ends after the bound: `retryAPIError` already hands that turn end on as any other API error, and the entry asks for a halt.
