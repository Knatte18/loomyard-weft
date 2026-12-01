---
round: 3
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
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: check-account-number-key-literal
      rounds:
        - 2
      status: resolved
---
Round 1's ten findings were resolved by round 2's review.
Round 2 raised two BLOCKING findings; the hand-spelled `registered_accounts` key in `CheckAccountNumber` was fixed and resolved in round 3.
The transcript-search loss remains: once the operator unsets the retired `accounts` list as the warning directs, a session launched before the change on a named account's directory is no longer found.
Round 3 carries it as `design`, and its fix is to read each kept run directory's `account.json` `config_dir` in the transcript search.
No fix touched it between rounds 2 and 3.
