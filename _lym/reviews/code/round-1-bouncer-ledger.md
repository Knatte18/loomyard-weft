---
round: 1
ledger:
    - key: merged-pr-landed-without-parent-holding-work
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: deleted-head-branch-stops-automatic-landing
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: resolver-rule-contradicts-equal-tree-landing
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: equal-tree-with-open-pr-still-merges
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: refused-landing-reads-github-every-tick
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: pr-open-still-names-ready-for-merged-pr
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-parent-texts-state-old-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: landing-texts-describe-only-unmerged-path
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: move-procedure-asks-whether-ready-ran
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: change-description-omits-unrun-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: landdeps-comment-lists-callers
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1: eleven findings, all open.
The two gating ones concern the new landing of an already merged beam in `internal/landingshed/finalize_mergedbeam.go`: it can report Done with the work missing from the local parent, and it stops when GitHub has deleted the head branch.
The rest are one open choice (an equal tree with an open pull request), one repeated GitHub read, and texts that still describe the old behaviour.
