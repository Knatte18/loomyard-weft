---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `docs/reference/claude-accounts.md` now says, after the fallback-cap sentence, that the cap lifts once the account's five-hour reading has reset since it was taken. Commit f02fc1871. No test applies, so no red-check.

F2 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Self-check

All four forks returned a report.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings. It noted that `accountreserve.go:24` carries no lift clause; the fork judged this not a finding, since the fix did not touch that text.

## Disputed

None.

## Deferred

None.

## Rulings

None.
