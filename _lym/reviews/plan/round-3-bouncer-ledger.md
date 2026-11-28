---
round: 3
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
    status: resolved
  - key: refused-restore-reported-as-busy-run
    rounds: [2]
    status: resolved
  - key: lock-free-merge-discards-landed-outcome
    rounds: [2]
    status: resolved
  - key: detach-marker-outside-anchor-dot-lym
    rounds: [2]
    status: resolved
  - key: backstop-card-test-import-cycles
    rounds: [2]
    status: resolved
  - key: new-tests-stand-in-for-repository-modules
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: agent-session-rows-lack-admissible-stand-in
    rounds: [3]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

The round 1 and round 2 keys are all resolved.

The two open keys are new in round 3 and concern the planned tests under `PATTERN-test-stand-ins`:
hand-written fakes and injected failures in place of repository modules,
and rows needing an agent session for which no admissible stand-in exists.
The second needs a choice recorded through the parent.

The review also observes, outside its finding rule, that card 5 may break tests relying on a zero `FinalizeLostRaces`.
It is not a finding and has no ledger key.
