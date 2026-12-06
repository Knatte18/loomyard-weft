---
round: 1
ledger:
    - key: research-preamble-status-open-while-acted-on
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: trial-size-ratio-directions-mixed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-report-location-claim
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised three consistency findings, all open.
F1 (`research-preamble-status-open-while-acted-on`) is the BLOCKING one: the study's preamble and index entry must say acted-on.
F2 (`trial-size-ratio-directions-mixed`) asks for both size ratios stated over the landing.
F3 (`summary-report-location-claim`) asks to reconcile the change description's location claim with the report's directory.
