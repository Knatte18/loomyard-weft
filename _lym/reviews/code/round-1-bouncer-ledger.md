---
round: 1
ledger:
  - key: exhausted-push-retry-mapping-unchecked
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: ref-poll-during-idle-period-unchecked
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: removed-tests-description-wrong-or-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: rebase-retry-triggers-comment-describes-deleted-recovery
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: file-comments-became-package-comments
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-nothing
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 found the production change right: the deleted push code has no caller left and the remaining push methods behave as before.
The six findings concern two checks lost with their tests (the exhausted-retry mapping, a ref poll during the idle period), the change description, and comments.
None is design-class or BLOCKING, so the loop converged in this round.
