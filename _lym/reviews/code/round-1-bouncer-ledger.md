---
round: 1
ledger:
  - key: failed-namespace-lookup-reads-as-no-holder
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: comments-call-foreign-namespace-pid-meaningless
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: doc-leftover-entry-matches-no-process-despite-inode-reuse
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review approved the diff with three findings, none gating.

- F1 (`failed-namespace-lookup-reads-as-no-holder`): `PIDInNamespace` answers the same for a gone process and a failed `/proc` read, so a live confined session can read as holding nothing. The proposed fix changes that function's signature and its callers' contract.
- F2 (`comments-call-foreign-namespace-pid-meaningless`): two comments are stale against the new pid translation.
- F3 (`doc-leftover-entry-matches-no-process-despite-inode-reuse`): the package doc's stated reason omits namespace inode reuse, which the start-time comparison covers.
