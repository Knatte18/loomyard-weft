---
round: 1
ledger:
  - key: board-synced-flag-outlives-its-retry
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: catch-up-refusal-doc-omits-deferred-push-code
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, and the review approved the diff with two LOW findings.

- `board-synced-flag-outlives-its-retry` (F1): `StartState.BoardSynced` stays set after a retry that ends in another refused exit, so a later deferred board push of the unchanged entry is refused with a notice and no sync.
- `catch-up-refusal-doc-omits-deferred-push-code` (F2): the `catchUpRefusal` doc names two exit codes where there are now three.
