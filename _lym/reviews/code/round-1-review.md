---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/waitshadow_test.go#TestWait_LogsSessionStateBesideItsClassification
    summary: No test catches a break in finalize putting an API-error stall on a died run's Result, the wiring whose absence was the reported defect.
    fix: "Add one row to TestWait_LogsSessionStateBesideItsClassification in internal/shuttleengine/waitshadow_test.go, or to the existing Wait test that drives a died outcome. The row scripts an API-error turn end that leaves the session idle-stalled with cause api-error and detail \"overloaded\", and then the strand dying. It asserts the returned Result's DeathCause == \"api-error\" and APIError == \"overloaded\" as literals. Unverified: that the test's drive hands the row the Result Wait returns. If it does not, put the row in the Wait test that does. Unverified too: that the new row fails once the finalize hook at internal/shuttleengine/wait.go:2093-2098 is removed."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttlecli/run.go:193
    summary: "lym shuttle run now prints apiError on a died outcome without deathCause, and the change description says every reader of APIError checks the outcome first, which this reader does not."
    fix: "In internal/shuttlecli/run.go, beside the existing `if result.APIError != \"\"` block, add `if result.DeathCause != \"\" { fields[\"deathCause\"] = result.DeathCause }`, so a died run's apiError reads as the stall it died in. In _lym/landing/summary.md, replace the sentence \"Every reader that acts on it checks the outcome first.\" with \"Every reader that branches on it checks the outcome first; `lym shuttle run` prints it beside the new `deathCause` key on such a died run.\""
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius names shed, but the diff also changes shuttle's finalize, which every agent run on every role ends through, and the Result and run-finished line every shuttle caller reads."
    fix: "In _lym/landing/summary.md under ## Merge danger, change the line `**Blast radius:** shed` to `**Blast radius:** shuttle`."
---

### [MEDIUM] The finalize hook that carries the stall onto the Result has no test

**Location:** `internal/shuttleengine/wait.go:2093-2098`, tested from `internal/shuttleengine/waitshadow_test.go`.

**Issue:** The reported defect is that the `api-error` cause never reached the died run's `Result`.
`TestAPIErrorStallBeforeDeath` pins the stall reader, and the producer and classifier rows build a `Result` by hand.
No test drives `finalize` to a died outcome after an API-error stall.
The hook could be removed, or its `outcome == OutcomeDied && !stopped` guard inverted, and every test would still pass.
The broad Wait-driven shadow test already scripts an API-error stall and a dead reading, so one row there closes the gap.

### [LOW] `lym shuttle run` prints a died run's apiError with no deathCause

**Location:** `internal/shuttlecli/run.go:193`

**Issue:** `finalize` now sets `Result.APIError` on a died run.
`shuttlecli` emits `apiError` whenever it is non-empty, so a `died` outcome now prints `apiError` with nothing saying it is the stall the session died in.
The change description at `_lym/landing/summary.md` says every reader that acts on `APIError` checks the outcome first; this reader does not.
`weaverengine`, `sheddriver/tackler.go` and `shedarbiter` do check it.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The diff changes `shuttleengine`'s `finalize`, which every agent run ends through.
It also changes the `Result` every shuttle caller reads and the `shuttle: run finished` log line.
A defect there breaks runs well outside shed's step loop.
The `two-way` door holds: the new `agent-api-error` value of the status envelope's `transient` key reads as an ordinary non-bounded class, and a revert removes it.

## Rejected

- code-correctness: a died run stopped through `StopStrand` from another handle can still get `DeathCause` api-error.
  The fact it reports is true: the session stood in an API-error stall when it died.
  The seats producer's own stops go through `handle.Stop`, which sets `stopMarked`.
  An outside stop of a stalled seat is someone unsticking it, and re-stepping it is the cheap recovery the board entry asks for.
  The `DeathCause` comment claims only "a run its own Stop ended", and the code honours that.

## Focus verdicts

Every focus entry was driven, and none was departed from.
The `run.shadow` read in `finalize` is on the Wait goroutine, which writes the shadow, and `run.shadow` is a value field, so it is never nil.
`apiErrorStallBeforeDeath` handles an empty slice, an unavailable shadow, and a stall followed by busy.
`agent-api-error` is not driver-bounded, so `LeavesToDriver` re-steps it once, and no enumeration of the bounded classes goes stale.
A mark already on the error still wins in `Class`.
An error that is both an API-error death and a death after a spawn refusal now classes `agent-api-error` instead of `host-resources`, and neither class is bounded.
Every path that maps a seat's died run goes through `diedError`.
The bouncer's judge still wraps a bare `ErrAgentDied`, and it is not a seat.
The error text keeps its prefix, and readers match it as substrings or through `errors.Is`.
The `Root-Cause:` trailer on 140700150 names the defect the diff removes.
