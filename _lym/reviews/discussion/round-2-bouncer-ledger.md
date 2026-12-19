---
round: 2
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
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: d9-cost-read-without-slug
      rounds:
        - 1
      status: resolved
    - key: d3-nil-git-rule-unmeetable
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: pattern-headroom-concurrent-runs
      rounds:
        - 1
      status: resolved
    - key: d10-pattern-entry-ruled-out-still-declared
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: d5-run-level-flow-unbuildable
      rounds:
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: d3-cli-stand-ins-open-to-new-use
      rounds:
        - 2
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised six findings. Round 2 closed three of them: the redundancy command, the stand-in exemptions, and the PATTERN.md headroom question, which the parent's added entry settled.

The cost-read-without-slug finding is closed too.

Two round-1 keys remain open.

- The internal tier1 tests: the fix listed four files and missed `auditseverity_test.go`.
- The D3 tier0 `git_calls` check: it is now named, but a carried gate call leaves it reading an older cost record. The same gap affects D9's figures.

Round 2 opened three keys.

- The record still declares the PATTERN entry the parent ruled out.
- D5's run-level flow cannot be built as prescribed. This one is the parent's to settle.
- D3's no-new-use list omits the CLI and shuttlefake stand-ins, and D6 folds agent-spawning verbs into a flow.
