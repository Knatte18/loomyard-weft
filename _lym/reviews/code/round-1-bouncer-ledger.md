---
round: 1
ledger:
    - key: account-seeding-duplicated-not-in-kit
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: account-names-repeated-literals
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: failed-seed-leaves-run-directory
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: seed-doc-names-xdg-state-home-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (first round, no prior ledger).
F1 maps to `account-seeding-duplicated-not-in-kit`: the logged-in account seed exists in battencli's `TestMain` and in loomcli's smoke helper, and belongs in one testkit package.
F2 maps to `account-names-repeated-literals`: the account directory and login file names are repeated literals, fixed by constants in that same kit.
F3 maps to `failed-seed-leaves-run-directory`: a failed seed exits without removing the run directory.
F4 maps to `seed-doc-names-xdg-state-home-only`: the doc omits the Windows `LOCALAPPDATA` case.
