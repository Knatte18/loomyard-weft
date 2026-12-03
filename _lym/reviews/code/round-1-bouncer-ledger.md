---
round: 1
ledger:
  - key: docgo-allowlist-reasons-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: change-description-figures-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docgo-destructive-bookkeeping-exception-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docgo-gitrepo-new-sole-caller-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docgo-teardown-lock-exclusive-takers-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pair-weft-branch-unreadable-primary-contract-lost
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docgo-executor-loop-section-unlicensed
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised only LOW findings.
Most concern claims the rewritten `internal/fabricengine/doc.go` makes or drops; the others are stale allowlist reasons, stale figures in the change description and a lost fail-closed contract in a `destroy.go` comment.

The review did not sweep the whole package for lost contracts or leftover rule detail.
