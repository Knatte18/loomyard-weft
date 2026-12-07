---
round: 1
ledger:
    - key: pytest-counts-reported-lost
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: listener-times-without-zone
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised two findings on the farm trial report.
The report said the farm's pytest counts were lost, but the review found them in the pyt hub's gate run records.
The listener's times carried no time zone.
