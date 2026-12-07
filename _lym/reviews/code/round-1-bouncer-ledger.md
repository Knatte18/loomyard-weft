---
round: 1
ledger:
  - key: read-counters-reported-as-pane-output
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: inferred-cause-stated-as-measured
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-rate-match-and-repeat-units
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: mouse-off-mode-change-unrecorded
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cpu-share-credited-to-wrong-scope-level
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: plain-echo-byte-count-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 reviewed the typing-lag study.
The two gating findings concern how strongly the report's text claims things:
which of the live server's reads are pane output, and whether the cause of the lag was measured or inferred.
The review found the results table and the answer that no reed option adds lag to be supported.
The rest are wording and consistency points in the report and the change description.
