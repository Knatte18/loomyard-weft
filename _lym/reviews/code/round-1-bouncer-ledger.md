---
round: 1
ledger:
  - key: bolt-doc-comment-lacks-stencils
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: hubwideroles-stale-prime-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised F1, the `SessionPlaces.Bolt` doc comment that omits stencils, and F2, the `hubWideRoles` comment that keeps the prime's old reason.
Both are local comment corrections whose text the review fixes.
Neither is gating, so the loop converges.
