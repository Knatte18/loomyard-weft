---
round: 1
ledger:
    - key: approval-store-path-redeclared
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: approval-store-test-seam-not-built
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: removed-entry-never-checked-to-exist
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: late-approve-write-outlives-cleanup
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-comment-store-under-seeded-home
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened five findings, all in `internal/creelcli/smoke_broker_test.go`.

The central question is how the test keeps its tenter approval out of the account's real store.
The review says the preferred test seam was skipped on a premise the pinned tenter does not bear out; its feasibility past the build is unverified.
If the seam is built, the store-path part of the other findings may become moot.
If the removal stays, the store path must come from `tenter.ApprovalStorePath()`, the written entry must be shown to exist, and the change description's claim that no seam is possible must state a measured reason.

The two LOW findings are an approve still writing at a timeout and a stale comment about where the store lies.
