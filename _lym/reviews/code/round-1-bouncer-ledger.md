---
round: 1
ledger:
    - key: readopt-remake-no-origin-branch
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: isreview-false-after-pair-and-board-gone
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: review-flow-test-handwrites-board
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: headof-test-handwritten-github
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: tasklabel-duplicate-constant
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: push-before-origin-record-written
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: cleanup-sweep-reaches-author-records
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: owner-archive-pushes-review-commits
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: sampler-land-open-to-all-layers
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: teardown-level-reads-network-under-prime-lock
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unknown-profile-found-after-pair-made
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: waiting-view-caps-review
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: old-review-pairs-lose-protection
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: halted-review-outlives-branch
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: review-first-pass-counts-slot
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hub-reconcile-fails-on-damaged-pair
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: all-digit-branch-unreviewable
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: default-branch-fetch-not-forced
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: subject-gone-blocks-wake
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: kept-cancelled-review-missing-from-notice
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: runcommitsahead-review-owes-push
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stale-help-comment-glossary-texts
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: change-description-overclaims
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised 23 findings, F1 to F23, in the order of the ledger keys above. Five are BLOCKING:

- F1 and F2 are design findings. A re-made review pair can become an ordinary pair over the author's branch, and a finished review's author branch can be deleted on origin.
- F3, F4 and F5 are consistency findings that cite PATTERN entries. They concern hand-written board and GitHub records in tests, and a duplicate label constant.

Most of the remaining MEDIUM findings share one theme: the review mark is not honored on every path that touches origin. The paths named are push timing, the cleanup sweep, the owner archive and the teardown level read. No earlier ledger exists.
