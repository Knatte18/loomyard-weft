---
round: 1
ledger:
  - key: narrowing-test-verifytree-stand-in
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: finalize-diff-ignores-key-scope
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: detached-runner-drops-diff
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: narrowing-guarantee-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: slot-report-waiting-claim
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: slot-report-every-run-table-unscripted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-slot-setting-misstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: help-and-doc-call-scope-all-whole
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-backgrounds-omit-narrowed-landing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: any-recorded-command-counts-as-pass
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: failed-narrowed-gate-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The open design questions sit around Finalize's narrowed `--diff` landing gate:
how its test drives the verified-tree record, whether the key's scope is honoured,
whether a capped agent call keeps the flag, which recorded passes count, and what covers a failed narrowed gate.
The consistency keys cover the text that describes the narrowing and the gate slot study.
