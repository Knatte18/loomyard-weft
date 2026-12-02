---
round: 2
ledger:
  - key: reexec-missing-reap-inherited-children
    rounds: [1]
    status: resolved
  - key: provision-refused-during-swap-hold
    rounds: [1]
    status: resolved
  - key: previous-binary-server-deletes-itself
    rounds: [1]
    status: resolved
  - key: start-lifts-refused-update
    rounds: [1]
    status: resolved
  - key: update-integrity-checks-untested
    rounds: [1]
    status: resolved
  - key: pending-update-second-caller-untested
    rounds: [1]
    status: resolved
  - key: swapped-flag-not-pinned
    rounds: [1]
    status: resolved
  - key: provisions-hold-untested
    rounds: [1]
    status: resolved
  - key: close-at-bound-end-untested
    rounds: [1]
    status: resolved
  - key: lease-down-before-protocol-untested
    rounds: [1]
    status: resolved
  - key: probe-refusal-branches-untested
    rounds: [1]
    status: resolved
  - key: smaller-added-branches-untested
    rounds: [1]
    status: resolved
  - key: update-bound-counts-only-successful-swaps
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: overview-misses-self-update
    rounds: [1]
    status: resolved
---
Round 1 raised fourteen findings, one BLOCKING.
Round 2 resolved all but F13, which the parent holds and the review carried as F1.
Round 2 key map: F1 to `update-bound-counts-only-successful-swaps`.
