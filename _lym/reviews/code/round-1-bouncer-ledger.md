---
round: 1
ledger:
  - key: stale-registered-account-doc-comments
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: overview-doc-describes-every-registered-account
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: accounts-reference-omits-unlinked-marker
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: empty-overview-misleading-next-pick-reason
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: narrow-show-subtest
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: duplicate-account-letters-test-helper
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The review approved the diff as doing what the amended entry asks.
Its open findings are stale wording in comments and docs, an understated blast radius, two test tidy-ups,
and one LOW edge case where the filtered overview is empty without a true reason.
None is gating.
