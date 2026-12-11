---
round: 1
ledger:
    - key: finalize-up-to-date-branch-narrows-tiers-1-2
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: adopt-gate-key-repeated-literal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: every-landing-runs-every-tier-claims
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1: three findings. F1 (decision) asks the parent to rule on the kept up-to-date `--diff` path. F2 (design) restores a named `AdoptGateKey` constant. F3 (consistency) rewords the "every landing runs every tier" claims, and applies only if F1 keeps the branch.
