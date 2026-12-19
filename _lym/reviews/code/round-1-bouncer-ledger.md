---
round: 1
ledger:
    - key: research-outcome-states-cause-without-slug
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: tenter-network-bullet-overstated-and-untraced
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
---
Round 1 opened two findings, both in documentation.

The first (F1) is in `docs/research/trial-step3-rer-1b9c97-decisions.md` and its index entry in `docs/research/README.md`: the added outcome clause states a cause instead of an action with a landing commit or slug.

The second (F2) is the new bullet in `docs/tenter-network.md`: it presents an extrapolated 31 KB as observed, generalises 16 tunnels to every restore, suggests the restore fails, and names no source or date.
