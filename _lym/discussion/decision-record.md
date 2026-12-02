## Goal

````markdown
Imported from [issue #367](https://github.com/Knatte18/loomyard/issues/367).

A Darn-Write seat halted the run as `failed` / `producer-hard-failure` after the agent's session stalled on an API error and then died.
The halt is not classed transient, so the driver's transient re-step never applied.

Trace excerpt, in order:

```
shuttle: session state ... state=busy cause=turn
shuttle: session state ... state=idle-stalled cause=api-error loop=running
shuttle: session state disagrees ... loop=running state=idle-stalled cause=api-error stands=loop
shuttle: session state ... state=dead cause=other loop=running
shuttle: run finished ... outcome=died cleanedUp=false
shedadapters: chair died or timed out ... producer=Darn-Write engine=seats outcome=died
shed: step refused kind=producer transient="" error="shedadapters: Darn-Write (seats): shuttle run outcome died: shuttle: the agent died before it wrote its outputs"
```

Why it is abnormal:

- The last cause shuttle saw before the death was `api-error`, an infrastructure failure, yet the step was refused with `transient=""`.
- The session state was recorded as `dead cause=other`, which drops the earlier `api-error` cause.
- The seat had been busy for roughly 16 minutes of work before the stall; a plain re-step would have been the cheap recovery.

What to do:

- Carry the `api-error` cause through to the final `died` outcome, so the seat's death reports why.
- Classify a seat death that follows an `idle-stalled cause=api-error` as transient, so the step loop re-steps it.

Provenance: task `budget-package-check`, from `loom-halt.md`.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - finalize-api-error-stall-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
