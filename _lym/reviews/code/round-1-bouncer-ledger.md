---
round: 1
ledger:
    - key: self-check-restates-dispositions
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: twill-judge-closing-step-after-dispositions
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: assist-cluster-fan-copies-fan-run
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: weaver-ok-on-unrelated-gate-failure
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: weaver-batch-inline-worktree-root
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: design-wrong
    - key: twill-writer-fork-pair-not-merged
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: verify-fix-trailer-shape-pointer-lost
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: make-change-list-error-names-head-only
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: implementer-trailer-shape-before-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened ten findings.

- Gating: the fix self-check restating the dispositions rules (BLOCKING) and the twill critical judge's step order (MEDIUM design).
- Shared-text coverage: the assistant's fanned cluster rules and the Weaver batch still hold inline copies.
- Awaiting the parent (`ly:orch`): whether Weaver may report OK over gate failures its cards did not cause, and whether the two twill writer-fork stencils stay separate. The decision record held no decision or ruling on either when the review ran.
- Smaller items: a lost trailer-shape pointer, a fill error naming one of three stencils, the landing summary's blast radius, and one line's placement.
