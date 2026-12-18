---
round: 2
ledger:
    - key: pattern-loom-core-declared-text-not-landed
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: beam-mark-test-prewrites-account-free-file
      rounds:
        - 1
        - 2
      status: resolved
    - key: four-pattern-entries-rewritten-without-decision
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: records-family-drops-real-git-steps
      rounds:
        - 1
        - 2
      status: resolved
    - key: pusher-test-serial-without-reason
      rounds:
        - 1
        - 2
      status: resolved
    - key: comments-explain-through-other-symbols
      rounds:
        - 1
        - 2
      status: resolved
    - key: recipe-row-misnames-table-rows
      rounds:
        - 1
        - 2
      status: resolved
---
Round 1 raised seven findings. Round 2 resolved five: the beam-mark test now runs on forked keys, the real-git cherry-pick and archive-rename steps are back, the pusher test runs in parallel, and the comment and recipe-row wording is fixed.

Two keys stay open, both on landing PATTERN text. The loom-core line departs from the declared text, and the range lacks the Pattern-Departure trailer and the description line the arbiter's ruling asks for (BLOCKING). The hub-events "and dobby" revert and the 4-byte cut in the loom-core line are not made (MEDIUM). Both fixes are fully specified by the review.
