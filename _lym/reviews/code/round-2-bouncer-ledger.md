---
round: 2
ledger:
    - key: cap-kill-in-tree-unreported-partial-report
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: scopeless-host-cap-per-process-only
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: mechanical
    - key: docs-overclaim-scopeless-fallback
      rounds:
        - 1
      status: resolved
    - key: outer-process-death-orphans-measurement
      rounds:
        - 1
      status: resolved
    - key: check-by-hand-cannot-show-scope-total
      rounds:
        - 1
      status: resolved
    - key: spawn-allowlist-test-not-named-unrun
      rounds:
        - 1
      status: resolved
    - key: signal-exit-printed-as-minus-one
      rounds:
        - 1
      status: resolved
---
Round 1 raised seven findings. Round 2 reports them resolved except one, and raised no new one.

- Open: the scopeless-host cap limits each process alone (round 2 review ID F1, carrying round 1's F2), down from MEDIUM to the review's LOW.
  The review says the arbiter's ruling arbiter-r1-602679 accepted this limit and that `ly:orch` has yet to close it.
  `fix` is `mechanical` because the finding says no change to the target is needed under the accepted option; its other option, a tree-wide cap in `internal/proc`, would be a design change.
- Below the round's bar and not raised: the doc comment of `RunMemoryCappedVia` does not say what `err` holds, leans on `RunMemoryCapped`, and narrows the meaning of `killed` wrongly.
- Converged at round 2.
