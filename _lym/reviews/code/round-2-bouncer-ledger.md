---
round: 2
ledger:
    - key: transcript-search-skips-pre-change-config-dirs
      rounds:
        - 1
      status: resolved
    - key: account-key-and-names-declared-twice
      rounds:
        - 1
      status: resolved
    - key: upsert-help-drops-run-settings-keys
      rounds:
        - 1
      status: resolved
    - key: unregistered-directory-records-default-usage
      rounds:
        - 1
      status: resolved
    - key: entry-owned-elsewhere-paths-untested
      rounds:
        - 1
      status: resolved
    - key: account-text-refusals-untested
      rounds:
        - 1
      status: resolved
    - key: registered-accounts-set-way-forward-unrun
      rounds:
        - 1
      status: resolved
    - key: blast-radius-understated
      rounds:
        - 1
      status: resolved
    - key: rewarn-after-key-set-change-unpinned
      rounds:
        - 1
      status: resolved
    - key: stale-listed-account-test-message
      rounds:
        - 1
      status: resolved
    - key: transcript-search-lost-after-retired-accounts-unset
      rounds:
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: check-account-number-key-literal
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1's ten findings were all resolved by round 2's review.
Round 2 raised two BLOCKING findings.
The first is that following the retired-key warning (unsetting `accounts`) ends the transcript search of pre-change named-account directories; the fix is a choice between a documented gap and an `account.json` route.
The second is the hand-spelled `registered_accounts` key in `CheckAccountNumber`'s way forward, to go through `registeredAccountsKey`.
