---
round: 1
ledger:
    - key: boardengine-doc-documents-dobby
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: fast-lane-spawn-retried-same-tick
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: board-skill-stale-queue-order-and-lane
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: dry-notice-waits-for-last-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
---
Round 1 mapping: F1 is `boardengine-doc-documents-dobby`, F2 is `fast-lane-spawn-retried-same-tick`, F3 is `board-skill-stale-queue-order-and-lane`, F4 is `dry-notice-waits-for-last-run`.
F1 is a PATTERN breach, a dobby sentence in boardengine's `doc.go`.
F2 is a lane task listed twice in the start candidates, so a failed spawn is retried in the same tick.
F3 is a stale board skill that lacks the `lane` field and the fast-lane start order.
F4 is a dry notice that wrongly requires no run going; its fix changes the condition, so it needs a fresh review.
