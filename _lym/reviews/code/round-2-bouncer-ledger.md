---
round: 2
ledger:
    - key: inprocess-ref-write-uppercase-sha
      rounds:
        - 1
      status: resolved
    - key: pinning-sentence-after-write-bullets
      rounds:
        - 1
      status: resolved
    - key: measured-add-differs-from-record-entry
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: mechanical
    - key: reflog-close-failure-double-entry
      rounds:
        - 1
      status: resolved
    - key: background-summary-lags-index-line
      rounds:
        - 1
      status: resolved
    - key: inprocess-ref-write-zero-sha
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised five findings; round 2 reports four of them resolved: the upper-case sha, the pinning sentence, the reflog close failure and the background summary.

- `inprocess-ref-write-zero-sha` (round 2 F1) is the only gating one.
  The guard in `updateTrackingRefInProcess` admits forty zeros, which `git update-ref` treats as a delete.
- `measured-add-differs-from-record-entry` (round 2 F2) stays with the run's parent: whether the 31-process count of the pushing add meets the order to count the first Add.
- Noted by the round 2 review and not filed: a partial reflog write could leave one malformed line, and `remoteTrackingRefPrefix` repeats `remoteTrackingPrefix`.
