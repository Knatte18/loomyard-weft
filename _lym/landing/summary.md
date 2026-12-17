# Read a first-turn API error and bound a run's API-error stall

A shuttle run whose session stalled on an API error could stand idle until its deadline.
The session state read `idle-stalled` with cause `api-error`, but the wait loop kept reading the run as `running`, and nothing acted on the stall.
Two holes let it stand.

## What changes

- **An API error that ends a run's first turn is read as the run's own.**
  `ReadAgentActivity` found a run's newest turn end through the engine's event parser, which yields no event from Claude's `StopFailure` line.
  With no earlier turn end past the prompt offset, the reading fell back to a skill-load turn end before the offset and dropped its error, so `AgentActivity.APIError` stayed false.
  `newestTurnEnd` in `internal/shuttleengine/activity.go` now first reads the session signals past the offset.
  When the newest turn end there is an API error, the reading uses that line: its transcript gives the activity, and the signal sets `APIError` and supplies the error text when the transcript gives none.
- **A run with no `APIErrorRetries` bounds its API-error stall.**
  `retryAPIError` returned without acting when the spec set no re-sends, so a pending API-error turn end waited out the run's deadline.
  The new `boundAPIErrorStall` re-sends the turn once after the stall has stood for `apiErrorStallBound`, ten minutes.
  The run then ends `OutcomeAPIError`, through `classifyDeadlineExpiry`, when the re-sent turn ends on an API error again, or when the stall still stands ten minutes after the re-send.
  A normal turn end or a session start clears the stall.
  A pause covering the run holds the action, as for the existing re-sends.
- The package doc, the `Wait` doc and `Spec.APIErrorRetries` describe the new zero-retries behaviour.
  The stall-watch study's preamble and index entry record cause 1 as fixed.

## Design decisions

- **The event parser stays as it is.**
  The issue asked for `Claude.ParseEvents` to read the `StopFailure` line.
  Its events drive the wait loop's held turn ends and the turn-end reads in `internal/gatefixer` and `internal/orchengine`.
  A new event kind there would turn every API error into a held turn end with a parent notice, on top of the existing re-send path.
  `ParseSessionSignals` already reads the line, so only the activity reading consults it, and the outcome the issue asks for, a first-turn API error reaching `ReadAgentActivity`, holds without that ripple.
- **Re-send, then end, rather than restart.**
  A re-send is the cheapest move and clears a passing server error.
  When it does not clear the stall, ending the run `OutcomeAPIError` hands the stall to the caller's own handling: the weaver counts it a lost attempt.
  The session-state shadow log still never acts; the bound lives in the API-error watch that already acts on these turn ends.
- **Ten minutes.**
  The bound leaves a watcher outside the run, which revives a session two idle minutes after an API error, time to act first, and stays well below the half hour a quiet window takes.
- **A usage-limit stall is left standing.**
  No re-send gets past the limit before its reset, and ending such runs would throw away sessions that carry on once the limit resets.

## Tests

- `TestReadAgentActivity` gains a row where an API-error line ends the run's first turn past the prompt offset: the reading now carries the error.
  A second row pins that a turn end newer than an API error clears it.
- `TestWait_APIErrorRetry` gains rows for a run with no retries:
  the stall is re-sent once at the bound and the agent finishes;
  the re-sent turn ending on an API error ends the run `OutcomeAPIError` and removes its own-window strand;
  a stall standing a bound past the re-send ends the run;
  and a usage-limit stall waits out the deadline with nothing typed.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
