---
round: 1
ledger:
    - key: clone-writes-gc-keys-outside-housekeeping
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: pair-add-process-bar-unmet
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: two-pushes-not-folded
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: origin-probes-not-dropped
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: in-process-answers-skip-ref-backend-check
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: fabricengine-tier1-figures-wrong-source
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: landing-duplicate-slug-last-wins
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: worktree-repair-relative-gitdir
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: post-checkout-logical-pwd
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: post-checkout-comment-credits-git
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: hub-build-added-process-unexplained
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: design-wrong
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened twelve keys and resolved none.

The gating ones are the clone's gc-key write outside `housekeeping.go`, the unmet process bar and the reftable gap in the in-process answers.
Three keys wait on a ruling from the run's parent: the process bar, the two-push fold and the origin probes.
The record held no ruling or `Added after Discussion` entry for any of them at this round.

The review rejected four candidates: the pattern background not updated for the registration write, the repair's doc comment naming no destruction-gate guard, the history read not going through the in-process reader, and the repair being made in process instead of dropped.
