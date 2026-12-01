---
dispositions:
  - id: F2
    disposition: fixed
---

## Changes

- F2: `internal/shuttleengine/claudeengine/accountverbs.go` `CheckAccountNumber` now writes the `--set` key as `%s.%d={}` and passes `registeredAccountsKey`, so the key name is the one constant.
  The rendered text is unchanged.
  Committed as `102d8dc3c`.
  Gate: `lym gate test ./internal/shuttleengine/claudeengine` passed, 977 passed and 0 failed.
  No test was added or changed, so no red-check applies.

F1 is a `decision`-class finding held by the parent, so it is neither fixed nor reported here.

## Self-check

All four forks returned a report.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
