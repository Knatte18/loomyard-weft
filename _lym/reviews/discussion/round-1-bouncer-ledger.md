---
round: 1
ledger:
    - key: d11-redundancy-command-refuses
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-stand-in-exemptions-contradict-pattern
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d4-internal-tier1-tests-have-no-home
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d9-cost-read-without-slug
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: d3-nil-git-rule-unmeetable
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: pattern-headroom-concurrent-runs
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
---
Round 1 is the first round. All six findings are open.

- The redundancy run in D11 is refused as written: the tag set does not match the report header, and the package patterns lack `./`.
- D3 exempts the scripted master and the verify closures from the stand-in rule, against the stand-in pattern and its inventory. D5's run-level flow builds on that exemption.
- D4's external test rig cannot serve the engine's internal-package tier1 tests.
- D9 reads a gate cost that may belong to another run.
- D3's nil-`Git` sentence cannot be met.
- The PATTERN.md headroom conflict with the other test-cut runs is for the run's parent to settle.
