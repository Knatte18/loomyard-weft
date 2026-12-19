---
round: 1
ledger:
  - key: panic-halt-lifted-by-runs-own-loop-write
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: failed-panic-reexec-never-retried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: shared-package-pass-goroutines-unwrapped
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: no-test-for-goroutine-panic-in-inprocess-pass
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: failed-panic-reexec-disables-replaced-binary-hold
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: goroutine-panic-racing-or-after-pass-end-owes-nothing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-mark-write-loses-halt
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-scan-refuses-new-bare-go-in-pass-code
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: spawn-doc-names-one-pass-hold
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: startready-doc-names-one-pass-hold
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-doc-omits-panic-halt-and-reexec
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The review approved the diff and filed no BLOCKING finding.
The open design concerns are how durable the panic halt is (what lifts it, and whether a failed mark write keeps it) and the recovery path of the panic re-exec (retry, and its effect on the replaced-binary hold).
Beyond those, the open items are goroutine coverage in shared packages, a missing test seam, a missing enforcement scan and three stale doc comments.
