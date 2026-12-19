---
round: 1
ledger:
    - key: signed-release-never-reaches-farm
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: release-gate-key-named-short
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: farm-host-docs-omit-release-gate-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pin-down-farm-marked-awaits-own-release
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-door-called-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened five findings.
The main one is in the design: the listener started during the release gate call is kept after signing, so no new Hello pushes the signed release and the awaits-own-release mark stays set.
Its fix changes the listener-replacement contract, so it needs a fresh review.
The other BLOCKING finding is a config key printed in short form.
The three LOW findings are descriptions of the farm host, the mark on a pin-down farm, and the merge-danger door in the change description.
