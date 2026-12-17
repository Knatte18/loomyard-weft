---
round: 1
ledger:
  - key: module-path-literals-beside-constants
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: farmkit-imports-module-test-support-against-d5
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: unrooted-scans-name-lym-owners
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: tier-reader-comments-name-only-tiergate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: netstate-missing-doc-and-overview-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: nestedmodules-parse-error-call-order
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unstarted-spawn-command-run-unlogged
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opened seven findings: one BLOCKING, two MEDIUM and four LOW.

- The scan cards (2, 3, 22, 23) repeat the module's directory and path as literals although card 3 declares constants for them.
- `internal/testkit/farmkit/peers.go`, a non-test lym file, would import the module's test support, which D5 forbids; no recorded decision allows it.
- Card 21's search lists only scans that name their roots, so walks without Roots still name lym owners to module files.
- The lower-severity items are stale tier-reader comments, a missing package doc and overview line for `internal/netstate`, an unfixed call order in card 17, and an unbounded unlogged-run path past card 22's process-start row.
