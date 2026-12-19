---
round: 1
ledger:
  - key: survival-retype-stuck-on-open-quote
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1: one finding, F1, in `internal/reedcli/smoke_selvage_keepalive_test.go`. A lost prefix ending between the two double quotes of the retyped survival line leaves bash in a quote continuation, so the retry loop fails at its deadline. It cannot cause a false pass. The finding text gives the replacement line and the comment reword.
