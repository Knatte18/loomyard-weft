# An interrupted compact no longer leaves the orch watcher in compacting

## What was wrong

When the operator interrupted the `/compact` the watcher had injected, no compaction boundary was ever written.
The compacting phase stayed put until the handoff timeout, 600 s by default, and a `refresh` request made meanwhile sat queued behind it.
After the timeout the request still did not run:
`tickIdle` started no cycle until a turn end had been read since the return to idle, and an idle, interrupted session makes none.
The context reading also stayed over the hard cap.
The hard trigger, held for the soft idle after the failed compaction, was picked ahead of the request, which shadowed the request.
Within the timeout the request aged out unserved.

## What changes

- **A compact that ended without completing leaves the phase.**
  The watcher records the sending time of the typed `/compact` in `State.CompactSendingAt`.
  A turn end read after it, with no compaction boundary found, means the compact ended without completing.
  The phase then returns to idle with `the compact ended without completing`.
  The boundary is searched first on every tick, so a compaction that did complete still completes the phase.
  The handoff timeout still applies, with `compaction timed out`.
- **Both aborts treat the session as at rest.**
  Either abort sets `LastDeferral`, which holds the automatic triggers for the soft idle as a timeout already did.
  It also sets the new `State.RestAfterAbort`.
  While it is set and no event has been read since, a pending request starts without waiting for a turn end.
  Creel's idle check still guards the pane.
  The next cycle start, a phase entry or a fresh launch clears it.
- **A held hard cap yields to a request.**
  `tickIdle` now checks each trigger's gates before picking one,
  so a hard cap held after a failed compaction no longer shadows a pending request.
  The order is otherwise unchanged: hard, then requested, then soft.
- The compacting phase moves from `watcher.go` to the new `watcher_compact.go`, which keeps `watcher.go` under its file-length ratchet entry, lowered from 1669 to 1463.
  The package doc describes the new abort and the request rule.

## Design decisions

- The interrupt itself leaves no signal a test can pin without a recording of the provider's transcript or hooks.
  The watcher therefore keys on what it already reads:
  a turn end after the typed compact with no boundary, and the timeout.
  An interrupt the operator follows with nothing typed is caught by the timeout,
  and the queued request then runs at once rather than being lost.
- A held hard cap yields only to a request.
  The automatic triggers still wait for a fresh turn end after an abort, so an interrupted compaction is never retried on its own without one.

## Tests

`TestCompact_UnfinishedCompactAbortsAndAQueuedClearRunsNext` drives a compact cycle on the hard cap with a clear request queued behind it.
One row ends the compact with a turn end and no boundary; the other lets the handoff timeout pass.
Both rows end in a note request for the clear, then in `/clear`.
On the code before this change the first row stays in compacting, and the second stays idle with the request unserved.

## Merge danger

**Door:** two-way
**Blast radius:** orch
