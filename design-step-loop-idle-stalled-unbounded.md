# Step loop keeps reading running over a weaver session idle-stalled on an API error

`step-loop-idle-stalled-unbounded` · Task · bug, shuttle, shed · draft

Depends on: [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md), [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md)

Imported from [issue #478](https://github.com/Knatte18/loomyard/issues/478).

## What happened

A run's weaver session read `idle-stalled` with cause `api-error` while its step loop still read `running`, and the loop's reading stood:

```
time=2026-12-16T13:34:09.429+01:00 level=WARN msg="shuttle: session state disagrees" loop=running state=idle-stalled cause=api-error stands=loop
```

The same halt lists `stopped shuttle runs: ly:peer-ssh-entry-link:weaver`.
The loop was still alive at 13:58:54+01:00, about 24 minutes later, when a SIGTERM ended it.

## Why it is abnormal

A session stalled on an API error does no work, yet the only sign in the note is one warning, after which the loop's `running` reading is kept.
The note does not show whether the weaver recovered in between.

## What to do

Check how long `stands=loop` can hold over an `idle-stalled`/`api-error` session.
Bound it: nudge or restart the session, or halt as `transient-stop`, when the session stays stalled.

Provenance: peer-ssh-entry-link/loom-halt.md
