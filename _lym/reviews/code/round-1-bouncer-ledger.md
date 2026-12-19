---
round: 1
ledger:
  - key: promote-unknown-dependency-unheld
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: creel-log-kind-key-unheld
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: broadrig-dead-helpers
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: boardengine-builders-partly-merged
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: boardcli-no-rig-file
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: stand-in-inventory-old-files
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the review found the moved production rules unchanged in behaviour.
All findings are about the test cut: two assertions lost their holder (a promote with a dangling dependency, the printed `kind` of a log entry), rig helpers are dead or only partly merged, and the stand-in inventory names the old files.
The reviewer ran no tests.
