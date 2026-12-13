---
round: 1
ledger:
    - key: research-preamble-commit-unsourced
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: research-outcome-states-result-not-action
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: retile-trial-slug-not-named-as-note
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-calls-recorded-ruling-unrecorded
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: research-index-order-and-host-case
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised five `consistency` findings on a docs-only change: the research report, its entry in the research index and the landing summary.
The BLOCKING one is the preamble's `commit` value, which the report's own text says was not recorded.
The review found the trial's conclusion, the quoted command and output, and the cited landing commit sound.
