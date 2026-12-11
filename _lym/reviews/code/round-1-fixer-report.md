---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report — code review, round 1

## Changes

Both findings share `runwatch_test.go`, so they are one commit: `f4933080e`.

- **F1:** a run's newest line dropped for age now restores the reading before it, as a drop after failed posts does.
  Both drops go through one `dropOldest` closure in `postWatchLines`, in place of a second copy of the restore.
  The `postWatchLines` doc and the `doc.go` run-watch bullet say so.
  The age row is renamed `ALineOwedAnHourAwakeIsDroppedAndItsStopOwedAgain`, ticks once more and wants the stop posted.
  It also asserts that nothing is posted at the drop, which keeps the row's earlier assertion.
  `_lym/landing/summary.md` says both drops restore the reading, and `lym loom validate-description` passes.
- **F2:** the failing-post row ticks once before the post fails, so the dropped line's `Before` is a running reading.

Both unverified facts were checked by one broken run of `TestRunWatch`:

- With the age branch dropping the line without the restore, the age row failed: `lines posted = []`.
- With `StatusSeen` and `ChildSeen` no longer cleared, the failing-post row failed: `lines posted = []`.

The code was restored, and the tree then matched the commit.
`lym gate test ./internal/dobbyengine` passed on the fixed code (1252 passed, 0 failed), and `lym loom lint-comments` is clean.

## Self-check

No fork found anything.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
