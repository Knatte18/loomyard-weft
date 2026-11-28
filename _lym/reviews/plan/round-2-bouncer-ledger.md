---
round: 2
ledger:
  - key: envkit-nil-seam-markers-for-nested-deps
    rounds: [1]
    status: resolved
  - key: leader-own-chain-link-conflicted-or-held
    rounds: [1]
    status: resolved
  - key: write-commit-tree-pinned-list-and-stdin
    rounds: [1]
    status: resolved
  - key: parent-merge-tip-lock-without-backstop
    rounds: [1]
    status: resolved
  - key: restore-way-forward-depends-on-later-card
    rounds: [1]
    status: resolved
  - key: pr-mode-read-failure-halts-not-lands-alone
    rounds: [1]
    status: resolved
  - key: upstream-lacks-errors-on-absent-tracking-ref
    rounds: [1]
    status: resolved
  - key: ledger-landings-written-under-push-skip
    rounds: [1]
    status: resolved
  - key: step-driver-misses-restore-refused
    rounds: [1]
    status: resolved
  - key: backstop-error-row-claims-no-merge
    rounds: [1]
    status: resolved
  - key: detached-checkout-names-missing-gitrepo-route
    rounds: [1]
    status: resolved
  - key: fabricengine-doc-false-after-detach-marker-reads
    rounds: [1]
    status: resolved
  - key: new-tests-unnamed-file-and-tier
    rounds: [1]
    status: resolved
  - key: acceptance-criteria-planned-outside-named-package
    rounds: [1]
    status: resolved
  - key: newest-landing-of-unlicensed-walk-cap
    rounds: [1]
    status: resolved
  - key: resume-restore-unreachable-on-detached-head
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: refused-restore-reported-as-busy-run
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: lock-free-merge-discards-landed-outcome
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: detach-marker-outside-anchor-dot-lym
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: backstop-card-test-import-cycles
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
---

Every round 1 key is resolved, as the round 2 review marks each prior finding.

The round 2 keys are all new.
The refused-restore key follows on from `step-driver-misses-restore-refused`:
the refusal is now classified as that finding asked, but the class it lands in is wrong, so it is tracked as its own key.
The open defects are in the detached-worktree resume path, the `landed` outcome across a re-entered Finalize,
the detach marker's location and the test packaging of the lock backstop.

The review also lists observations outside its finding rule; they are not findings and have no ledger key.
