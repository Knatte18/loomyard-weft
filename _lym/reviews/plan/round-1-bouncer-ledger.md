---
round: 1
ledger:
  - key: release-down-not-in-lease-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: install-under-lock-skips-decide
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: container-check-unrunnable-on-neve
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: lymrelease-missing-testmain
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: release-down-lifecycle-lost-on-reconnect
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: release-chunk-handoff-loses-order
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hubevents-doc-important-kinds-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: endrole-kill-cuts-install
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: release-dir-step-skip-undefined
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: write-release-replace-leaves-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: farmlisten-doc-drain-sentence-under-extends
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cli-cobra-quarrycli-line-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-doc-not-updated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: credential-dir-comments-omit-release-key
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

## Cross-round record

Round 1 raised 14 findings: 4 BLOCKING, 3 MEDIUM, 7 LOW.

- The refusal and install logic (cards 8 and 9) holds the weightiest defects: a release cause that never reaches the lease refusal, that cause lost on reconnect, an install that does not re-decide under the machine-wide lock, and chunk order.
- Card 11 asks for a container check on a machine with no container tool. This needs a ruling from the parent or the operator.
- Card 2 creates a test package with no `TestMain`.
- The rest are stale docs and comments, and small gaps in the install and release-write steps.
