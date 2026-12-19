---
round: 1
ledger:
    - key: reapprove-path-misread-as-fault
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: step1-records-unstated-gaps
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: step2-records-unstated-gaps
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: dropin-claimed-for-both-machines
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: forced-commands-permitlisten-unproved
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: wsl-offer-no-host-filed-as-fault
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: swap-check-called-wsl-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: step3-repeat-crosses-cap-unsaid
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: tailnet-address-committed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: step4-cause-does-not-follow
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 reviews a documentation diff: the live-trial report `docs/research/peer-machines-live-trial.md` and its index entry in `docs/research/README.md`.
The main defect is that the report files the documented re-approve of an already-approved peer as lym faults and says Septim approved through tailnet discovery.
The other BLOCKING findings are board-entry items in steps 1 and 2 left without a "recorded", "not run" or "not captured" statement.
The rest are local wording and accuracy fixes.
All ten are open.
