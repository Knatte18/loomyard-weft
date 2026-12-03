```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out (fix-proposal lens, F1–F4).

**MEDIUM: F3, `internal/boardengine/beammodes.go:88`**
- Changed text: `// Name is the account as its usage lines name it: its hub letters and its number.`
- Problem: the proposed wording states a behaviour the code does not have, because the usage lines never name the account.
- Evidence:
  - The doc on `AccountUsageLines` (`beammodes.go:382`) says "account's usage at now as plain text lines, without the account's name", and its body never reads `account.Name`.
  - The name in the account block comes from `shuttleengine.AccountUsage.Name` (`internal/battencli/overviewaccounts.go:33-39`), not from a `HubAccount`.
  - `HubAccount.Name` is only written, by `hubAccountOf` (`overviewaccounts.go:53`). My grep of `boardengine`, `battencli`, `beamcli` and `hubgeom` showed no read of it.
- Sound alternatives: state only what the value is (`// Name is the account's hub letters and its number.`), or delete the unread field together with its assignment.

I built no case against the F1, F2 or F4 proposals.

Tool calls:
1. `grep` for `HubAccount{`, `hubAccountOf`, `AccountUsageLines(` and `.Name` reads in four packages: my context did not show who reads `HubAccount.Name`.

I created no throwaway repositories.
