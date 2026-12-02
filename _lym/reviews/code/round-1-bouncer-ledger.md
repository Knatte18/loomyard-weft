---
round: 1
ledger:
  - key: clone-reads-lose-reftable-fallback
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: classify-rewrite-two-way-ancestry
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: worktree-parser-labels-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: clone-guard-options-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pattern-gitrepo-boundary-section-inconsistent
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-claims-engine-tests-removed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, none recurring, since it is the first round.
Three are gating design findings at MEDIUM: the lost reftable fallback in two clone reads, and two test gaps in `TestGitReads` (worktree labels, clone guard options).
The `ClassifyRewrite` pair read is a scope finding whose fix changes a callback contract, so it needs a fresh review.
The pattern background file and the change description findings are local text fixes.
