---
round: 3
ledger:
    - key: d11-redundancy-command-refuses
      rounds:
        - 1
      status: resolved
    - key: d3-stand-in-exemptions-contradict-pattern
      rounds:
        - 1
      status: resolved
    - key: d4-internal-tier1-tests-have-no-home
      rounds:
        - 1
        - 2
      status: resolved
    - key: d9-cost-read-without-slug
      rounds:
        - 1
      status: resolved
    - key: d3-nil-git-rule-unmeetable
      rounds:
        - 1
        - 2
      status: resolved
    - key: pattern-headroom-concurrent-runs
      rounds:
        - 1
      status: resolved
    - key: d10-pattern-entry-ruled-out-still-declared
      rounds:
        - 2
      status: resolved
    - key: d5-run-level-flow-unbuildable
      rounds:
        - 2
        - 3
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d3-cli-stand-ins-open-to-new-use
      rounds:
        - 2
      status: resolved
    - key: d3-stand-in-bar-blocks-bracket-flows
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-kept-prespawn-test-stands-on-deleted-fakes
      rounds:
        - 3
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised six findings and round 2 five.
By round 3 all of them are closed except the D5 run-level one.
The parent ruled that D5 drops the run-level flow, and the added entries say so, but D5's main text still lists it.

Round 3 opened two BLOCKING keys.

- The bar on `shuttlefake.Reed` and `shuttlefake.Engine` in new tests leaves the batch-bracket flows of D5 and D6 and the parent-merge wedge with no way to be built.
  The bar came from the round-2 fix.
- The kept `TestRun_RefusesBeforeSpawn` builds on `fakeGit` and the `planindex` fake, which D3 and the fifth acceptance criterion delete.
