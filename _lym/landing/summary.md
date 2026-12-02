# A seat death in an API-error stall is transient and names its cause

A seat whose agent session stalled on an API error and then died halted the run as a producer hard failure.
Two defects combined:
shuttle's `Result` for the died run carried nothing of the API error, since the final `dead` state's cause replaced it,
and the seats producer wrapped every death alike in `shuttleengine.ErrAgentDied`,
which `shedtransient.Class` maps to no class unless a spawn was refused for EAGAIN just before.
The step loop re-steps only a transient failure, so a cheap re-step never happened.

## What changes

- **shuttle reports the stall a run died in.**
  `finalize` reads the session states the wait recorded.
  On a died run that its own `Stop` did not end, it sets the new `Result.DeathCause` to `api-error`, and `Result.APIError` to the stall's text,
  when the newest state that is neither `dead` nor `unknown` is an `idle-stalled` stall with cause `api-error`.
  A session that started a new turn after the stall and then died does not count.
  The `shuttle: run finished` line logs `deathCause`.
  `shuttleengine.ErrAgentDiedOnAPIError` is the sentinel a caller wraps for such a death.
- **The seats producer wraps the cause.**
  For a died chair, and for a writer seat that ended the step by dying,
  `MultiLLMProducer` wraps `ErrAgentDiedOnAPIError` and the error's text beside `ErrAgentDied`.
  The error then reads, for example,
  `shuttle run outcome died: shuttle: the agent died before it wrote its outputs (shuttle: the agent's session stood stalled on an API error: overloaded)`.
- **The classifier makes it transient.**
  `shedtransient.Class` maps `ErrAgentDiedOnAPIError` to the new class `agent-api-error`.
  The class is not driver-bounded, so the step loop re-steps the failure once;
  a second failure goes on to the Go driver's ordinary transient rule.

## Design decisions

- The death cause is derived from the shadow session states, and the wait loop still never branches on them:
  the outcome stays `died`, and only the Result's report and the producer's error change.
- A run ended by its own `Stop` gets no death cause, since the stop, not the stall, ended it.
- `Result.APIError` keeps its meaning on an `api-error` outcome and now also carries the stall's text on such a died run.
  Every reader that acts on it checks the outcome first.
- Only the seats producer wraps the new sentinel.
  The other producers that map a died shuttle run, such as the bouncer's judge and the burler halves, still wrap `ErrAgentDied` alone.

## Tests

- `TestAPIErrorStallBeforeDeath` pins which session histories read as a death in an API-error stall, the issue's trace among them.
- `TestMultiLLMProducer_MapsTheLeadResult` and `TestMultiLLMProducer_MapsAWriterThatEndedTheStep` each gain a row for a death in an API-error stall:
  the error names the API error and wraps both sentinels.
- `TestClassAndMark` gains a row that classes such an error `agent-api-error`.

## Merge danger

**Door:** two-way
**Blast radius:** shed
