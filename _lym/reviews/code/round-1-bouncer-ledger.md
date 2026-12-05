---
round: 1
ledger:
  - key: keyon-log-config-key-not-in-full
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: rolerequests-literals-duplicate-named-constants
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: knockoff-row-always-left-out-of-column
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: escalation-preamble-extends-record-and-resume
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: autonomy-file-body-assertion-removed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: byte-aim-unmet
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-autonomy-table-background-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: two-narrow-renderrolefile-tests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: settablepertask-assertion-pins-specs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised nine findings, all still open.
F1 and F2 (BLOCKING) are pattern violations in `internal/orchcli/rolerequests.go`: a split config-key log attribute and duplicated module and key-path literals.
F3, F4 and F5 (design, MEDIUM) are an orch-role contract gap at the knock-off row, an over-wide escalation preamble, and a removed autonomy-table body assertion.
F6 (decision) is deferred to the parent.
F7, F8 and F9 are LOW consistency findings.
