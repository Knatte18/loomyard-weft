---
round: 1
ledger:
  - key: dotnet-denial-cause-placed-untraced
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: local-baseline-no-restore-build-time
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: quoted-command-omits-tier-host
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: notice-quoted-with-tier0-for-all
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: summary-warm-transfer-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings, all in the research report or the change description, all local text corrections.
None is design-class or BLOCKING, so the loop converges.
