---
round: 2
ledger:
    - key: readopt-remake-no-origin-branch
      rounds:
        - 1
      status: resolved
    - key: isreview-false-after-pair-and-board-gone
      rounds:
        - 1
      status: resolved
    - key: review-flow-test-handwrites-board
      rounds:
        - 1
      status: resolved
    - key: headof-test-handwritten-github
      rounds:
        - 1
      status: resolved
    - key: tasklabel-duplicate-constant
      rounds:
        - 1
      status: resolved
    - key: push-before-origin-record-written
      rounds:
        - 1
      status: resolved
    - key: cleanup-sweep-reaches-author-records
      rounds:
        - 1
      status: resolved
    - key: owner-archive-pushes-review-commits
      rounds:
        - 1
      status: resolved
    - key: sampler-land-open-to-all-layers
      rounds:
        - 1
      status: resolved
    - key: teardown-level-reads-network-under-prime-lock
      rounds:
        - 1
      status: resolved
    - key: unknown-profile-found-after-pair-made
      rounds:
        - 1
      status: resolved
    - key: waiting-view-caps-review
      rounds:
        - 1
      status: resolved
    - key: old-review-pairs-lose-protection
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: halted-review-outlives-branch
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: review-first-pass-counts-slot
      rounds:
        - 1
      status: resolved
    - key: hub-reconcile-fails-on-damaged-pair
      rounds:
        - 1
      status: resolved
    - key: all-digit-branch-unreviewable
      rounds:
        - 1
      status: resolved
    - key: default-branch-fetch-not-forced
      rounds:
        - 1
      status: resolved
    - key: subject-gone-blocks-wake
      rounds:
        - 1
      status: resolved
    - key: kept-cancelled-review-missing-from-notice
      rounds:
        - 1
      status: resolved
    - key: runcommitsahead-review-owes-push
      rounds:
        - 1
      status: resolved
    - key: stale-help-comment-glossary-texts
      rounds:
        - 1
      status: resolved
    - key: change-description-overclaims
      rounds:
        - 1
      status: resolved
    - key: sampler-land-key-literal-repeated
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: standing-stands-test-stands-in-for-fabricengine
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 23 findings; the round 2 review marks all but F13 and F14 resolved.

Still open from round 1:
- F13 (`old-review-pairs-lose-protection`) returns as F26. The Merge danger entry in the change description omits the records-branch push the arbiter's ruling names. It is now a consistency finding, with a mechanical text fix.
- F14 (`halted-review-outlives-branch`) returns as F27, a LOW decision for the parent. The arbiter accepted the gap, and the decision record needs an Added entry that says so.

New in round 2, both BLOCKING consistency findings:
- F24 (`sampler-land-key-literal-repeated`): the `"land"` key is a literal in two modules, against one named constant.
- F25 (`standing-stands-test-stands-in-for-fabricengine`): TestStanding_Stands hand-writes the answers of a seam that fabricengine fills, against PATTERN-test-stand-ins.
