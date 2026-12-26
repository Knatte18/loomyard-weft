---
round: 1
ledger:
  - key: bugfix-commits-lack-root-cause-trailer
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: kept-off-lease-expectation-unchecked
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: filelock-acquirewithin-misses-free-lock
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: lock-wrapper-doc-omits-free-lock-guarantee
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blocked-writer-test-cleanup-order
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The review approved the diff and filed five findings, all open.
The two gating ones are the missing `Root-Cause:` trailers for the bounded lock acquire and the lost resync debt, and the kept-off farm route expectation that is now computed from the record under test.
The three LOW ones are the same acquire defect in `lymnet/internal/filelock`, the missing guarantee in the `AcquireWriteLockWithin` comment, and the cleanup order in the blocked-writer subtest.
