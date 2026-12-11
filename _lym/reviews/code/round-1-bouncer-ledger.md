---
round: 1
ledger:
  - key: render-warning-dropped-by-boardcriticalsection-writes
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: merge-and-batch-doc-comments-omit-render-warning
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, neither gating.

- `render-warning-dropped-by-boardcriticalsection-writes` (F1): the render warning reaches only the writes that already returned a report.
  Writes built on `boardCriticalSection`, and `FileFrontTask`, still drop it.
  The fix changes return signatures and result types, and the review leaves one caller unverified, so it is marked `design-wrong`.
- `merge-and-batch-doc-comments-omit-render-warning` (F2): two doc comments in `internal/boardengine/board.go` need one added clause each.
