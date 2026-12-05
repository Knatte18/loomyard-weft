---
round: 1
ledger:
  - key: rewritten-tag-test-skips-origin-fetch
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: mixed-shape-profile-replaced-as-flat
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-comment-at-reconcile-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three findings.
F1 (rewritten-tag test never reaches the fetch in `tagsOriginLacksByTree`) is gating.
F2 (mixed-shape profile replaced whole by `ReinterpretFlatProfiles`) and F3 (stale comment above `RefuseHubWithoutBolt`) are not.
Each finding's fix text names the exact edit, so all three are mechanical.
