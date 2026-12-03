---
round: 2
ledger:
    - key: add-lockdir-restore-extra-mutation-entry
      rounds:
        - 1
      status: resolved
    - key: no-test-branch-delete-gate-refusal
      rounds:
        - 1
      status: resolved
    - key: failed-records-prune-ends-removal
      rounds:
        - 1
      status: resolved
    - key: add-branch-resolve-ignores-skip-flags
      rounds:
        - 1
      status: resolved
    - key: moved-verbs-keep-steps-structs
      rounds:
        - 1
      status: resolved
    - key: doc-overstates-destructive-runner-location
      rounds:
        - 1
      status: resolved
    - key: destructive-guard-reason-names-moved-call
      rounds:
        - 1
      status: resolved
    - key: narrow-failed-pair-prune-test
      rounds:
        - 1
      status: resolved
    - key: executor-header-misstates-contents
      rounds:
        - 1
      status: resolved
    - key: redundant-kept-branch-guard-row
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened the ledger with a missing test of a branch-delete gate refusal as its one gating item,
beside behaviour differences from the base, leftover steps structs, and stale or overstated comment and test text.

Round 2 reports all of those resolved.
It also finds that the premise of the missing-test item was wrong: a subtest present at the base already held the kept task branch.
The guard row added for that item is therefore redundant, which is the one open item and is BLOCKING.
Its fix removes the row and moves the row's kept-reason assertion into the base subtest.
