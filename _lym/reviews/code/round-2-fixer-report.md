---
dispositions:
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- **F8** (`a556fec58`, `dfa8f33c3`):
  - `pickorder.go`: `judgeStoredAccounts` holds the body of `judgeAccounts` after its refresh, and `judgeAccounts` refreshes and then returns it.
  - `accountrow.go`: `pickRow` calls `judgeStoredAccounts`, and the `writeSettledRow` comment now says the accounts are judged under the lock from stored readings alone, so no request runs there.
  - `accountenv.go`: `launchConfigDir` refreshes the hub's candidates before `readAccountFile`, as `writeSettledRow` does.
  - The follow-up commit corrects `launchConfigDir`'s doc comment, which said "without writing" though the refresh writes the usage records.
- **F9** (`eb1cc645b`): the contract test's doc comment says it takes tier3, is run by hand only, and why.
- No test was added or changed, so no red-check was owed.
- `lym gate test ./internal/shuttleengine/claudeengine` ran tier0 with 1164 passed, 0 failed and 11 skipped, before the comment-only rewraps.
  `go vet` and `lym loom lint-comments` pass on the final tree.

## Self-check

- fix-code-correctness, LOW: `launchConfigDir` refreshes for every setting and its doc comment said "without writing". Fixed: the refresh is what the review asked for, the comment now names the usage records it writes.
- fix-proposal, LOW: same finding as above, merged. Fixed the same way; guarding the refresh to `auto` was not made, since the review's change is as proposed and its cost is at most one request per stale account per ten minutes.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None. F10 and F11 are decision-class and went to the parent.

## Rulings

None.
