---
round: 1
ledger:
  - key: hub-base-template-read-widens-failure
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: cpu-profile-claim-unreproducible
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two non-gating findings.
F1 (`hub-base-template-read-widens-failure`): `readHubBaseFile` reads a seed-only module's template base before the early return, so an unreadable base beside an absent file now fails a reconcile run without `SeedDefaults`.
F2 (`cpu-profile-claim-unreproducible`): the change description's CPU-profile paragraph names no command and compares unlike scopes.
