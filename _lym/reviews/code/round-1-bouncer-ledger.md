---
round: 1
ledger:
  - key: race-fix-missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: own-toolchains-comment-overclaims
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two non-gating findings.
The race fix commit 29c62d0c1 states its cause in the body but carries no `Root-Cause:` trailer (F1).
The comment on `farmRig.ownToolchains` says more than holds: it applies to Go only (F2).
