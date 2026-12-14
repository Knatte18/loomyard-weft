---
round: 1
ledger:
  - key: placed-log-omits-tiled-flag
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: doc-log-sentence-before-placement-lock
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened two LOW findings and the review approved the diff.

- `placed-log-omits-tiled-flag` (F1): `logPlaced` in `internal/kwinplace/flow.go` logs the tile index among the target desktop's tiles without the report's Tiled flag, so tile=-1 can mean tiled on another desktop.
- `doc-log-sentence-before-placement-lock` (F2): in `internal/kwinplace/doc.go` the new sentence on the post-move log precedes the sentence about taking the placement lock.

The review rejected one candidate, that the reported output may lag like the frame, as unverified and now pinned by a live contract test.
