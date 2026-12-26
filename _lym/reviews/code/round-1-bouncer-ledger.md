---
round: 1
ledger:
  - key: config-write-defence-overstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: undefended-risks-neither-accepted-nor-open
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: open-risks-omits-recorded-bounds
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: vetting-item-cites-wrong-commit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: landing-item-omits-operator-halt
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round): the defects are in what `docs/security.md` says and leaves out.
It overstates the refusal of config writes to agent sessions, leaves a hostile dependency and a compromised provider neither accepted nor open, and built Open risks without all the bounds its cited sources record.
Two smaller items: a wrong commit citation and a missing operator halt on landing.
`open-risks-omits-recorded-bounds` is marked `design-wrong` because its fix asks for a fresh pass over the sources, whose result the finding text does not fix.
