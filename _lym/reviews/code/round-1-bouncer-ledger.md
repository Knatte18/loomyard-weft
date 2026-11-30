---
round: 1
ledger:
  - key: startover-stale-ahead-of-on-failed-clear
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: past-plan-approval-misses-code-ring
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: ahead-verdict-gate-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: ahead-of-writers-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: counts-as-planned-empty-recipe-default
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: snapshot-plan-parse-error-swallowed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pair-records-tip-broken-worktree-unwrapped
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: snapshot-fetch-by-sha-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: counts-as-planned-ahead-of-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: set-ahead-of-git-path-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: ahead-check-seat-no-config-role
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: summary-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: end-raddle-entry-skips-ahead-of-clear
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opens the ledger with every finding of the review.

The gating items are the stale `ahead_of` mark after a failed clear on entry, the "past plan approval" walk that skips the code review ring, and missing tests for the verdict gate and the board writers that carry `ahead_of`.
The rest are smaller correctness faults, test gaps, a seat without an agents.yaml role, an understated blast radius and a boardengine doc promise one writer does not keep.

The seat-role fix is marked `design-wrong` because it adds a config role whose skill list the finding does not fix.
