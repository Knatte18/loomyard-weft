---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Both guards are pinned in TestCompact_CompletesOnBoundaryAfterEntryAndIdle. Row one is added as proposed in substance, with one turn end after the boundary (landBoundaryFollowedBy) rather than none, as a healthy compact followed by a turn end reads. Row two is not a separate table row: the at-sending-time turn end is an assertion step every row of that test runs, which needs no table widened with an expected phase."
  - id: F2
    disposition: fixed-differently
    reason: "doc.go and the tickIdle comment are reworded as proposed. The RestAfterAbort line reads 'No turn end may follow such an abort' instead of the proposed 'The session made no turn end the watcher could wait for', which is wrong for the turn-end abort, where a turn end was read and consumed."
---

## Changes

- **F1** (`fca1f9f52`), `internal/orchengine/watcher_compact_test.go`, `TestCompact_CompletesOnBoundaryAfterEntryAndIdle`:
  - a step before the boundary lands appends a turn end stamped at `CompactSendingAt` and expects compacting with no abort reason;
  - a new row, `a timed turn end read with the boundary`, reads a turn end stamped after the sending on the tick that finds the boundary.
  - Red-checked at tier0, with the code restored after each break:
    - without the sending-second comparison in `turnEndAfterSending`, the rows `no turn end after the boundary`, `a turn end answered after the boundary` and `a timed turn end read with the boundary` failed with `a turn end at the sending time left compacting`;
      the `an unconfirmed compact` row passed;
    - with the turn-end check moved ahead of the boundary search in `tickCompacting`, `a timed turn end read with the boundary` failed: phase idle, zero `CompactionBaseline`, an abort recorded.
- **F2** (`27f67194c`): comments reworded in `internal/orchengine/state.go`, `internal/orchengine/doc.go` and `internal/orchengine/watcher.go`.
- `_lym/landing/summary.md`: from the self-check, the heading `Both aborts treat the session as at rest.` now reads `Both aborts let a request start without a turn end.`; `lym loom validate-description` passes.

`lym gate test ./internal/orchengine` passed 422 of 422 at tier0 with both fixes in the tree.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, the change description's stale "at rest" heading: fixed as proposed.

## Disputed

## Deferred

## Rulings
