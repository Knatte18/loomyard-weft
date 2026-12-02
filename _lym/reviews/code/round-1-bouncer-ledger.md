---
round: 1
ledger:
    - key: covered-split-drops-covering-vet
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: covered-share-test-wrong-tier
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: covered-tier-without-args-admitted
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: env-docs-claim-every-command-same-env
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: covers-docs-stale-after-split
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings, all open.
F1 (`covered-split-drops-covering-vet`) is the main defect: an all-covered split drops the covering tier's own command.
F2 (`covered-share-test-wrong-tier`) puts the new test under tier1 instead of tier0.
F3 (`covered-tier-without-args-admitted`) requires `{args}` for admission.
F4 and F5 are doc corrections.
Each review fix text names the exact edit, so all are mechanical.
