---
round: 1
ledger:
  - key: directives-miss-root-pattern-fallback
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: teardown-clear-refusal-names-worktree-root
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-test-sandbox-clear-subfolder-anchor
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: geometry-worktreeroot-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: plancontextfindings-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hardenshed-package-doc-sandbox-root-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the review approved but raised seven findings (F1 to F7 map to the keys above in order).
The three gating ones concern how far the anchor-then-root reading of `PATTERN.md` reaches into the directive stencils, and the move of the harden sandbox to the anchor (refusal text and test cover).
The rest are stale doc comments and the change description's blast radius.
