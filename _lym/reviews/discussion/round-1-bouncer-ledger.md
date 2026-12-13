---
round: 1
ledger:
  - key: tented-merge-task-cannot-merge
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: webster-reset-writes-code-store-from-tent
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: commit-hook-environment-refuses-own-git-add
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: host-staging-enters-nested-repository
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: symlinked-stage-directory-escapes-worktree
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: commit-all-switch-not-carried-end-to-end
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: commit-message-hooks-and-message-file
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pushed-floor-moves-before-reset-swap
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: resolver-shim-directory-recognition-unstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: host-operations-symlink-swap-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: latency-figure-unmeasurable-and-reach-unproven
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: code-store-variable-and-own-branch-source-unresearched
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: reset-without-commit-on-detached-head-undefined
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: path-form-reset-needlessly-brokered
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: global-location-options-and-alias-config-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-reflog-lines-and-stale-shim-script
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: broker-timeout-message-disagrees-with-client
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened 17 findings from four lenses and the handler, all of them new.

The themes are these:

- **Flows left without a route once the tent loses its store grant:** merge tasks, webster reset, commit hooks and `commit -a`.
- **Host execution over tent-controlled input:** nested repositories, a symlinked stage directory, symlink swaps and a floor that moves before the swap.
- **Contracts and facts not stated:** message hooks, the resolver's shim rule, the source of the code store and own branch, and the latency measurement.

The LOW findings cover reset forms, global options, stale artifacts and the timeout message.
