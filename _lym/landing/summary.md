# Bound how long a run stands stalled on an API error

A session whose turn the provider's API ended on an error could stand idle until the run's deadline.
The only sign was one `session state disagrees` warning, after which the loop's `running` reading was kept.
There were two holes, both closed here.

**First-turn errors are now read.**
The event parser yields no event from a `StopFailure` hook line,
so the activity reading missed an API error that ended a session's first own turn.
It now reads the session signals too, and reports the error even when the transcript lacks it,
taking the text from the hook line when the transcript gives none.

**A standing stall is now bounded.**
A run whose spec sets no `APIErrorRetries` re-sends the turn once after the stall has stood for ten minutes.
It ends `api-error` when that does not clear the stall: the re-sent turn fails again within ten minutes,
no turn starts within ten minutes, or no re-send can be delivered within twenty.
An ungated run with every output file written ends `done` at once.

Such an end carries `DeathCause` `api-error`.
These callers now treat it as a failure worth re-running, and other callers read an `api-error` outcome as before:

- Burler review and fix retry it like a died attempt.
- Multi-seat chairs and writers, the Bouncer judge and Webster's Master return an error
  wrapping `ErrAgentDiedOnAPIError`, which classes as a transient `agent-api-error` stop.

The same applies to a run that spends its `APIErrorRetries`.
The Bouncer judge's `api-error` end with no verdict used to degrade the call and now fails it,
a rejected model's included, so it spends no bounce budget.

Closes #478

## Design decisions

- **Re-send, then end.** The ten-minute wait leaves a watcher outside the run time to revive the session first.
- **Awake, unpaused time.** Sleeps, pauses, usage-limit waits and gate waits do not count against either bound.
- **A later failure is a new stall.** A re-sent turn that starts and fails after the bound gets its own bound and re-send.
- **The re-send is recorded.** `RunState.APIErrorResend` lets a later wait on the same stall keep its bound
  and type no second line.
- **Usage-limit stalls are left standing** in a run with no `APIErrorRetries`.
  No re-send gets past the limit before its reset, so such a stall still waits out the run's deadline.
  A spec that sets `APIErrorRetries` still re-sends such a turn like any other API error.
  Resuming it at the reset is not part of this change.
- **A rejected model is no stall.** It still ends the run at once, with no `DeathCause`, and is not re-run.
- The Master-ended-early errors moved from `runlevel.go` to `mastererrors.go` in `websterengine`.

## To check

- A re-sent turn that fails again is held for 30 seconds before the usage limit is read,
  so the transcript entry can land first (`boundAPIErrorStall`).
  That 30 seconds always covers the transcript write is unverified.
  If it does not, a usage-limited run ends `api-error` instead of standing.
- In a run with no `APIErrorRetries`, a usage-limit stall reads `idle-stalled` with cause `api-error`
  and has no bound short of the run's deadline (`boundAPIErrorStall`).
- A first bound starts when a wait reads the error line, not at the line's own time,
  so a later wait over a stall not yet re-sent starts that bound over.
- The `refusedResume` check in `retryAPIError` reads the usage limit on the same tick as its turn-end line,
  where the same late transcript write could apply.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
