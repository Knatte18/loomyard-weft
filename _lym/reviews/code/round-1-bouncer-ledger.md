---
round: 1
ledger:
    - key: git-call-halving-bar-not-reached
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: cancelflow-replay-installed-before-hub-copy
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: after-figure-misstated-in-study-and-summary
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: beam-grouping-project-membership-unasserted
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: landpull-rows-copy-hub-each
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: catchupflow-unreachable-origin-not-restored-on-failure
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: readoptflow-origin-urls-not-restored-on-failure
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: catchupflow-fsck-step-leaves-tracking-ref-deleted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: dobbyflow-view-reader-leaves-state-record
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: teardownflow-resume-states-comment-overclaims
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: wire-test-comment-names-deleted-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened eleven keys, all still open.

- The halving bar needs a decision from the run's parent: the measured figure is 5436 tier1 git processes against a baseline of 8476, about 36 percent lower.
- The cancel flow's ordering breaks the hub-fixtures rule of PATTERN-test-isolation.
- The other keys cover misstated text, dropped or unexplained coverage, shared-hub state that steps leave behind, and stale comments.
