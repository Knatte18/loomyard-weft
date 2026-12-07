# loom: waiting on a long gate run counts against the seat's session time limit and halts the run

`gate-wait-session-limit` · Task · bug, shed, gate, loom · running · Code-Burler-Review

Imported from [issue #417](https://github.com/Knatte18/loomyard/issues/417).

## What happened

A Darn-Write session whose work was long `lym gate test` runs, each about 25 minutes, hit its session time limit before writing its report.
An agent can only poll such a call in the foreground, so most of the session went to waiting.
The run halted:

```
Darn-Write (seats): the chair's session timed out and was stopped; elapsed 3h0m1s, limit 3h0m0s, last session state busy (cause turn); way forward: run lym loom resume, which starts the row over in a fresh session
```

## Why it is abnormal

Time spent waiting on lym's own gate runner counts against the session limit the same as agent work.
A task whose gate runs are long can therefore halt as `blocked` while the session is behaving as instructed,
and the way forward starts the row over in a fresh session.

## What to do

Leave time spent waiting on a running gate call out of the session limit, or extend the limit while one is in progress.

Provenance: task `area-outside-needs-survey`, notes `Darn-Write.md`, `loom-halt.md`.
