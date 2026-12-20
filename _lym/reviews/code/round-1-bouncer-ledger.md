---
round: 1
ledger:
  - key: farm-update-after-signing-gets-short-grace
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: release-wait-not-tied-to-deploy-in-flight
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: placetier-doc-omits-release-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, all about the new longer wait for a farm refusal that lacks only this machine's own release.

- The wait covers signing but not the farm's update that follows, which still has the short update grace.
- The wait keys on the listener's mark alone, so it also applies when no deploy is running.
- The `placeTier` doc comment does not list the new bound.
