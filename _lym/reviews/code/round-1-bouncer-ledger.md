---
round: 1
ledger:
    - key: sweep-test-stand-in-remover
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: merge-danger-door-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: non-linux-remover-unsupported-noise
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: namespace-cleanup-registered-late
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 raised four findings, all open.

- The `TestSweep` rows fill the `removeDenied` seam with a hand-written remover, and no test drives the sweep with `cleanupcli`'s real one. This gates the round.
- The change description calls the door two-way, though `lym cleanup --apply` now deletes trees it could not delete before.
- Off Linux, a permission denial now also reports "unsupported operation".
- The Linux remover test registers its namespace cleanup only after the setup script succeeds.
