---
round: 1
ledger:
    - key: fault-study-preamble-not-acted-on
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: driver-lock-step-does-not-guard-probequiet-read
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: readrun-worktree-teardown-landing-row-dropped
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: origin-seam-held-lock-busy-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: failed-capture-end-stop-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: unused-injection-points-in-production
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: tier1-git-figure-not-from-committed-tree
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised seven findings, all open.

- The gating ones are the fault study's stale preamble and index entry, and the held driver lock's step, which can pass without the reading it is meant to guard.
- Three are coverage lost with deleted tests: the Worktree-Teardown landing row, the origin seam's busy-on-lock report and the failed drift-capture end.
- Two concern leftover injection points in production code and a tier1 figure measured before the last commit.

The review reports that the three changed tier2 flows passed. Its claims about what a test would miss come from reading, not from breaking the code.
