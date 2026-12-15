---
round: 1
ledger:
  - key: resolve-worktree-error-swallowed-in-own-records-commit
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: records-commit-handler-path-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: records-commit-refusal-wording-code-shim
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pattern-tent-git-writes-placement-rule-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-strandbroker-line-omits-records-commit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: landing-summary-overstates-pattern-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings. Two are gating: a failed `LYM_WORKTREE` resolve that the callers overwrite so the commit falls back into the tent, and a missing test that sends a records commit through the broker handler. The other four are LOW: refusal wording, a stale PATTERN-tent-git-writes rule, a docs/overview.md line and the change description.
