---
round: 1
ledger:
    - key: transcript-search-skips-pre-change-config-dirs
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: account-key-and-names-declared-twice
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: upsert-help-drops-run-settings-keys
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: unregistered-directory-records-default-usage
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: entry-owned-elsewhere-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: account-text-refusals-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: registered-accounts-set-way-forward-unrun
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: rewarn-after-key-set-change-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: stale-listed-account-test-message
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised ten findings: F1 to F10 in the review order, mapped to the keys above.
The two BLOCKING ones are F1 (pre-change named-account directories missing from the transcript search) and F2 (duplicated account key and default/auto constants).
F3 is a MEDIUM scope finding about the upsert help.
The rest are test gaps, a merge-danger blast radius and wording.
