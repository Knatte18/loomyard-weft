---
round: 1
ledger:
  - key: inprocess-ref-write-uppercase-sha
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: pinning-sentence-after-write-bullets
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: measured-add-differs-from-record-entry
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: reflog-close-failure-double-entry
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: background-summary-lags-index-line
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings, all open.

- The upper-case sha finding (F1) is the only gating one. It was relabelled from LOW to BLOCKING because it cites the same-bytes condition of `PATTERN-gitrepo-client-boundary`.
- The pinning sentence (F2) and the background summary (F5) are wording gaps in the pattern background file.
- The measured-add question (F3) is left for the run's parent to rule on: whether the 31-process count of the pushing add meets the record's order to count the first Add.
- The reflog close failure (F4) could append a second reflog entry through the git fallback.
