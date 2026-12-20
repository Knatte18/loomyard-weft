---
round: 1
ledger:
    - key: verify-sites-without-parent-merge
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: test-stand-in-for-parent-merge
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: paused-lock-wait-halt-untrue
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: merge-advice-after-merge
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: merge-error-becomes-gate-error
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: dirty-tree-comment-false-for-new-caller
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: env-landing-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round: seven findings, all open.

The largest is coverage: only the loom verify gate merges the parent before halting on a budget-only result, while the webster, weaver and guard-pass verify steps do not, and the landingshed gates are unchecked.
The second BLOCKING one is that the new test scripts the parent-merge seam, so the real merge and its wiring run in no test.
The rest concern the halt's wording and behaviour after a paused lock wait, a made merge or a failed merge, and two stale comments.

Left unsettled by the reviewer: whether a conflict-resolution session can run beside the row's live session, and whether a parent merge-in already runs before the PR-Review and Finalize gates.
