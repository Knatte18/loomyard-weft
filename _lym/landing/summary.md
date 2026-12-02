# Classify a seat death after an API-error stall as transient

A seat whose agent session stalled on a provider API error and then died halted the run as `failed` / `producer-hard-failure`.
The step was refused with no transient class, so the step loop never re-stepped it, although a plain re-step is the cheap recovery.
The death was recorded as `dead cause=other`, which dropped the earlier `api-error` cause.

Now the death carries its cause through to the step's error, and the step loop re-steps it.

Closes #367

## What changes

- `shuttleengine`: a run that ends `died` while its session stood stalled on an API error reports it on `Result`.
  `Result.DeathCause` is `api-error` and `Result.APIError` holds the stall's text.
  `Result.APIError` is documented as also set on such a died run, besides an `api-error` run.
  Both stay empty on every other run.
  The run-finished log line gains a `deathCause` field.
- `shuttleengine`: new `ErrAgentDiedOnAPIError`, which shuttle never returns itself.
  A caller that turns such a died result into an error wraps it, as it does `ErrAgentDied`.
- `shedadapters`: the Multi-LLM producer wraps `ErrAgentDiedOnAPIError` and the error's text beside `ErrAgentDied`.
  This covers a died chair and a writer seat whose run ended `died`.
  A writer's wait error carries no death cause and stays a plain `ErrAgentDied`.
- `shedengine` / `shedtransient`: new transient class `TransientAgentAPIError` (`agent-api-error`), matched by `errors.Is` on `ErrAgentDiedOnAPIError`.
  The check sits before the host-resources match, so the more specific class wins.
- `shuttlecli`: `lym shuttle run` prints `deathCause` beside `apiError` on a died run, and its help says so.

## Design decisions

- The stall is read from the session states already folded in shadow mode.
  `apiErrorStallBeforeDeath` takes the newest state that is neither dead nor unknown.
  The death counts only when that state is `idle-stalled` with cause `api-error`.
  A session that left the stall for a new turn before it died, or stalled on no output, does not qualify.
- A run ended by its own Stop is never marked, because it died of the stop, whatever stall its session stood in.
- The death is classed through a named error, never the error text, matching the other classes read this way.
- Wait's classification is unchanged; the cause is only reported on the finished `Result`.

## To check by hand

- The finalize path that fills `DeathCause` and `APIError` (`internal/shuttleengine/wait.go`) has test coverage only through the one `Wait` classification row.
  Check the remaining paths by hand, such as a Stop-ended run and a death seen before the session state fold.
- Nothing ran a seat against a real provider API error; the end-to-end re-step is covered only by the unit tests.

## Merge danger

**Door:** two-way
**Blast radius:** shed
