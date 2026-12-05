# orchengine: an interrupted compact no longer sticks the watcher

An operator who interrupted the orch's `/compact` in the pane left the watcher in `phase: compacting` with `stuck` empty.
The compact would never finish, so a later `lym orch refresh` sat queued as `cycle_request` behind the phase.
No `lym orch` verb moved the cycle on: `withdraw` removes only the pending request, and `stop` resumes the same session.

The watcher now notices a compact that never completed and leaves `compacting`.

- A turn end stamped in a later second than the typed `/compact`, with no compaction boundary, aborts the cycle with `last_abort_reason` set to `the compact ended without completing`.
  A turn end stamped within the same second, or carrying no time, aborts nothing, and the phase then waits for the handoff timeout.
- A compact with no boundary past the handoff timeout aborts with `compaction timed out`, as before.
- Either abort sets `LastDeferral`, which holds the automatic triggers for `orch.soft_idle_s`, and a pending request then starts next.

## Design

- `State.CompactSendingAt` records the sending time of the typed `/compact`.
  Only a turn end whose second is later than that of the sending time counts as the compact ending, so the turn end that preceded the `/compact` never aborts a healthy compact.
  A turn end read on the same tick as the boundary completes the compact instead of aborting it.
- `State.RestAfterAbort` is set by an abort on a compact that never completed and cleared when any cycle starts.
  No turn end may follow such an abort, yet `tickIdle` required one for every trigger.
  A pending request now starts without one while no event was read since the abort, and creel's idle check still guards the pane.
- `tickIdle` now decides each trigger's readiness inside its own branch.
  A hard cap held by a failed compaction yields to a pending request instead of blocking it.
  Before, the hard cap won the switch and the request never ran.
  The hold still blocks the automatic triggers for the soft idle, and the soft-trigger deferral is unchanged.
- The compacting phase moved from `watcher.go` into the new `watcher_compact.go`, unchanged apart from the abort path.
  The file-length ratchet for `watcher.go` drops to match.
- `doc.go` describes the abort, the held hard cap yielding to a request, and the request starting without a turn end after an abort.
  `CompactSendingAt` and `RestAfterAbort` are documented in `state.go`.

## Tests

`TestCompact_UnfinishedCompactAbortsAndAQueuedClearRunsNext` runs an interrupted compact and a handoff-timeout compact, each followed by a clear request queued behind the phase.
Each ends in the clear running once, with no second compact.
`TestCompact_CompletesOnBoundaryAfterEntryAndIdle` gains a case where a timed turn end is read with the boundary and the compact still completes.
Every case of that test also checks that a turn end stamped at the sending time does not abort.

## To check by hand

- Check that the guards keeping the turn-end abort off a healthy compact cover every case:
  the `CompactSendingAt` comparison in `turnEndAfterSending` (`internal/orchengine/watcher.go`)
  and the boundary-before-abort order in `tickCompacting` (`internal/orchengine/watcher_compact.go`).
  The tests pin a turn end stamped at the sending time and one read with the boundary, not other timings within the same second.
- No run against a live orch pane: the interrupt was exercised through the watcher test environment only.

## Merge danger

**Door:** two-way
**Blast radius:** orchengine
