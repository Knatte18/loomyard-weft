---
round: 1
ledger:
  - key: envkit-nil-seam-markers-for-nested-deps
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: leader-own-chain-link-conflicted-or-held
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: write-commit-tree-pinned-list-and-stdin
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: parent-merge-tip-lock-without-backstop
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: restore-way-forward-depends-on-later-card
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pr-mode-read-failure-halts-not-lands-alone
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: upstream-lacks-errors-on-absent-tracking-ref
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: ledger-landings-written-under-push-skip
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: step-driver-misses-restore-refused
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: backstop-error-row-claims-no-merge
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: detached-checkout-names-missing-gitrepo-route
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fabricengine-doc-false-after-detach-marker-reads
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: new-tests-unnamed-file-and-tier
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: acceptance-criteria-planned-outside-named-package
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: newest-landing-of-unlicensed-walk-cap
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

First round, so every key is new and open.

The heaviest defects sit in the batch leader and the backstop:
paths the cards leave undefined or that would wedge later lock takers (the leader's own chain link, an absent tracking ref, the push skip).
The rest are gaps between cards and the code they name (pinned lists, seam markers, error classification, package docs),
one card-order dependency, and wording or test-placement corrections.
