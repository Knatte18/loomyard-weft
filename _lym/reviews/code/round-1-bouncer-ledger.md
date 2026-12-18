---
round: 1
ledger:
    - key: testmain-prefix-missing-space-gateslot-mismatch
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: unrequested-step-loop-signal-wait
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: shuttleengines-still-imports-tmuxkit
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: leaf-packages-doc-stale-lymtemp-fswatch
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1 raised five findings (F1–F5). F1 is the gating one. The testmain rename dropped the space after "testmain:" in gitentry.go and pushers.go, so gateslot's machine-finding match fails. The other four are a decision on the unrequested step-loop signal wait (F2), shuttleengines' remaining tmuxkit import (F3), the stale leaf-packages rule document (F4) and the change description's merge-danger door and blast-radius values (F5). No earlier ledger exists.
