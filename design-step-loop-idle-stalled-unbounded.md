# Step loop keeps reading running over a weaver session idle-stalled on an API error

`step-loop-idle-stalled-unbounded` · Task · bug, shuttle, shed

Depends on: [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md), [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md)

Imported from [issue #478](https://github.com/Knatte18/loomyard/issues/478).

## What happened

A run's weaver session read `idle-stalled` with cause `api-error` while its step loop still read `running`, and the loop's reading stood:

```
time=2026-12-16T13:34:09.429+01:00 level=WARN msg="shuttle: session state disagrees" loop=running state=idle-stalled cause=api-error stands=loop
```

The same halt lists `stopped shuttle runs: ly:peer-ssh-entry-link:weaver`.
The loop was still alive at 13:58:54+01:00, about 24 minutes later, when a SIGTERM ended it.

The study `docs/research/stall-watch-holes.md`, cause 1, found a second hole on the same path:
an API error in a session's first own turn is never read,
since `Claude.ParseEvents` drops the `StopFailure` hook line, so `ReadAgentActivity` reports no error.

## Why it is abnormal

A session stalled on an API error does no work, yet the only sign is one warning, after which the loop's `running` reading is kept.

## What to do

- `Claude.ParseEvents` reads the `StopFailure` hook line, so an API error in a session's first own turn reaches `ReadAgentActivity`.
- Bound how long `stands=loop` holds over an `idle-stalled`/`api-error` session:
  nudge or restart the session, or halt as `transient-stop`, when the session stays stalled.

Provenance: peer-ssh-entry-link/loom-halt.md
