---
round: 2
ledger:
    - key: finalize-up-to-date-branch-narrows-tiers-1-2
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: adopt-gate-key-repeated-literal
      rounds:
        - 1
      status: resolved
    - key: every-landing-runs-every-tier-claims
      rounds:
        - 1
      status: resolved
---
Round 1 raised three findings. Round 2 resolved the adopt gate key literal, now a named `AdoptGateKey` constant. The "every landing runs every tier" wording finding is resolved because the arbiter's choice (b) makes those claims hold. The one open key is the up-to-date `--diff` narrowing of tiers 1 and 2 in `narrowedGate`. It is BLOCKING and design, and the fix is a set of deletions the ruling already names.
