---
round: 1
ledger:
    - key: crash-occurrence-undercount
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: rate-numerator-denominator-mismatch
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: crash-reports-misread
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: sentinel-atime-guess-as-fact
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: history-misses-farm-environment-commits
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: local-crash-commands-missing
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: change-description-repeats-wrong-claims
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: commit-time-not-utc
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 reviewed the crash-cause study, its index entry and the change description.
The main defects are a crash undercount that feeds the rate figures,
and a reading of the three crash reports that the logs do not support, which weakens the candidate cause.
