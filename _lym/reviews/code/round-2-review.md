---
verdict: APPROVED
findings:
  - id: F1
    carries: F5
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/apierrorretry.go#boundAPIErrorStall
    summary: The usage limit is still read on the tick its hook line is read when a re-sent turn ends on an API error inside the bound, so a re-sent turn that hits the usage limit can end the run before its transcript marker lands.
    fix: "In boundAPIErrorStall in internal/shuttleengine/apierrorretry.go, hold the end of a re-sent stall whose newest turn end is a new one (resent is true and watch.offset differs from watch.resentOffset) until that turn end has stood a short settle, so the transcript entry the usage-limit reading needs can land first. Add a case to the first switch, `case resent && watch.offset != watch.resentOffset && stalledFor < apiErrorRetryBackoff: return Result{}, false, nil`, where stalledFor is already awakeSince(watch.readAt, watch.readExcluded) and readAt is set when that new turn end is read; apiErrorRetryBackoff is the package's 30-second constant in the same file. Unverified: that 30 seconds always covers the transcript write; the late write is stated by the sessionShadow comment in internal/shuttleengine/waitshadow.go and was not reproduced. Extend the comment line above the usage-limit read to say both reads wait: the first bound for a stall, the settle for a re-sent turn's new failure. Add one row to TestWait_APIErrorRetry at zero retries whose re-sent turn reacts START then a line the fake engine reads as usage-limited (set usageLimitLine to that line), expecting OutcomeTimeout with one gap at apiErrorStallBound; the fake answers the limit at once, so the row pins the no-end rule and not the timing."
  - id: F2
    carries: F9
    severity: LOW
    class: decision
    location: internal/shuttleengine/apierrorretry.go#boundAPIErrorStall
    summary: A usage-limit stall reads as idle-stalled with cause api-error yet keeps no bound short of the run deadline.
    fix: "Leave the code in place; the choice is the parent's: accept the exclusion, or bound a StopFailure usage-limit stall by the limit's reset, which needs Wait's usage-limit wait started from the session signal, since Claude's event parser yields no held turn end from a StopFailure line. The arbiter's ruling on F9 reads: \"Accept the gap. A usage-limit stall stays out of the API-error stall bound, since no re-send or end before the limit's reset mends it, and the run deadline still bounds it. Keep the code as it is.\" The code still leaves such a stall standing on the first-bound path (the usage-limit read before the re-send), so the ruling's premise holds there; no listed added entry settles the held finding, so it is carried."
prior:
  - id: F1
    status: resolved
    answer: endOnAPIError sets DeathCause to SessionCauseAPIError on every non-rejected api-error end; mapOutcome and writerExit, both burler producers fresh and resumed, the bouncer judge and Webster's Run map it to an error wrapping ErrAgentDiedOnAPIError, which shedtransient.Class reads as agent-api-error; a rejected model keeps no DeathCause and stays unrecognized.
  - id: F2
    status: resolved
    answer: A turn start leaves pending false without clearing stallResentAt, and an API error read at least apiErrorStallBound of awake time after the re-send, timed by its stamp, clears it and opens a new stall; the lateError row pins it.
  - id: F3
    status: resolved
    answer: The send-failure branch ends the run once stalledFor reaches twice the bound; the sendsNeverLand row pins it.
  - id: F4
    status: resolved
    answer: awakeSince subtracts the excluded time observePause added since readAt or the re-send, which covers sleeps, pauses, usage-limit waits and gate waits; the pausedAfterSend rows pin it.
  - id: F5
    status: open
    answer: The first-bound path now reads the limit only once the bound passed, but a re-sent turn's new failure is still read for the limit on the tick its line is read; carried as F1.
  - id: F6
    status: resolved
    answer: An ungated run with every output file ends done at once; a gated one stays under the bound and its gate is evaluated by finalize when the bound ends it done.
  - id: F7
    status: resolved
    answer: The judge's died branch takes OutcomeAPIError and judgeDiedError wraps diedError; the fixer's departure, a not-started api-error wrapping ErrAgentDied and not ErrNotStarted, is sound, since re-stepping a start mends no rejected model.
  - id: F8
    status: resolved
    answer: docs/overview.md now names the one re-send after a fixed bound, the api-error end and the usage-limit exception.
  - id: F9
    status: open
    answer: Held by the parent and no listed added entry settles it; carried as F2 with the arbiter's ruling quoted.
  - id: F10
    status: resolved
    answer: RunState.APIErrorResend records the re-sent turn end's offset, time and excluded time, restored only for that offset with the excluded time capped; the resentAgo rows pin it.
  - id: F11
    status: resolved
    answer: The usage-limit sentence of retryAPIError is limited to a spec with APIErrorRetries, OutcomeAPIError covers the no-limit stall, and SettlerAPIErrorRetries drops both stale claims.
  - id: F12
    status: resolved
    answer: The description names the multi-seat, Webster, burler, bouncer and landing handling, and the blast radius reads shed; the fixer's narrowing to multi-seat rows matches landingshed reading the chair's outcome itself.
---

### [MEDIUM] A re-sent turn's usage-limit failure is read before its marker can land

**Location:** `internal/shuttleengine/apierrorretry.go#boundAPIErrorStall`

**Issue:** Carries round 1's F5.
`boundAPIErrorStall` holds its usage-limit read until a bound has passed, and its own comment gives the reason: the transcript entry the read needs may land after the turn end's line.
That holds for the first bound of a stall.
When the re-sent turn fails inside the bound, `retryAPIError` sets a new `watch.offset` and resets `watch.limited`.
The first switch then matches neither case, since the second one needs `watch.offset == watch.resentOffset`.
So the limit is read on the very tick the new line was read, and a read that comes before the marker lands answers false.
The run then ends `OutcomeAPIError`, though the doc of `Spec.APIErrorRetries` and the F9 ruling both keep a usage-limit stall standing.
`Claude.TurnEndUsageLimited` reads the transcript the line's `transcript_path` names, so the timing applies to the real engine.

### [LOW] A usage-limit stall keeps no bound short of the run deadline

**Location:** `internal/shuttleengine/apierrorretry.go#boundAPIErrorStall`

**Issue:** Carries round 1's F9, held by the parent.
The arbiter ruled to accept the gap and keep the code, and filed the follow-up as a board note.
No added entry settles the held finding, so the prior-round rules carry it as a decision.

## Focus answers

- **The api-error end through every producer.**
  `endOnAPIError` gives a non-rejected `OutcomeAPIError` end `DeathCause` `api-error`.
  `seatSpec` sets no `APIErrorRetries`, so chairs and writers reach the bound.
  `mapOutcome` and `writerExit` map such an end to `diedError`, which wraps `ErrAgentDiedOnAPIError` with the text.
  `shedtransient.Class` reads that error as `agent-api-error`, so the step halts as a transient stop.
  Both burler producers retry it like a died attempt, fresh and resumed.
  Two in a row wrap the stall error, and so does a fork-count mismatch followed by a stall.
  `burlerengine.halfOf` carries `APIError` and `DeathCause`.
  Webster's `Run` checks the stall ahead of its outcome switch, and `masterStalledError` wraps the sentinel.
  The bouncer judge fails the call through `judgeDiedError`, which spends no bounce.
  A rejected model carries no `DeathCause`.
  It stays an unrecognized outcome in the multi-seat, burler and Webster mappings, and in the bouncer it reads as a plain `ErrAgentDied`.
  The weaver counts the end as a lost attempt.
  The landing fixer and fix review read it as no report.
  Tackler and arbiter set re-sends and already hand on `api-error`.
- **The life of a stall.**
  A revived re-send that fails much later opens a new stall: `pending` is false after the turn start, and the error, timed by its stamp, falls past the bound.
  A quick failure ends the run at once, because the new offset skips the hold case.
  The usage-limit read on that path is F1.
  A send that never delivers ends the run at twice the bound.
  A new Wait over a re-sent stall restores the record at the matching offset, so it keeps the bound and types nothing.
  A normal turn end or a session start clears the stall, so no session that finished a turn after the re-send is ended.
  A re-sent turn that works for less than the bound and then fails ends the run.
  That is the stated design.
  One gap stays below BLOCKING, so this incremental round does not raise it: `readAt` is the moment a Wait reads the line, not the line's stamp.
  A later Wait over a stall that was never re-sent therefore starts its first bound over.
- **Time counted.**
  Both bounds subtract the growth of `run.deadlineExcluded`.
  That is everything `observePause` keeps out of the run deadline: sleeps, paused intervals, usage-limit waits and gate waits.
  While a pause covers the run, `retryAPIError` returns before it acts.
- **Usage-limit timing.**
  On the first bound the read waits until the bound has passed, which leaves the marker time to land.
  On a re-sent turn's new failure it does not wait (F1).
  A limited stall is neither re-sent nor ended on the first-bound path.
- **Zero re-sends with every output on disk.**
  An ungated run ends done at once.
  A gated run stays under the bound.
  When the bound ends it, it is finalized as done and its gate is evaluated, so a failed gate reports as a done run with a failed gate.
- **Comments and docs.**
  The comments in `apierrorretry.go`, `engine.go`, `run.go`, `doc.go`, `spec.go` and `wait.go` agree with the code, and so do the `agentshuttle.go` comment, the passage in `docs/overview.md` and the change description.
