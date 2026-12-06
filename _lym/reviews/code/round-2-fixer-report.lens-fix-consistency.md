```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F8 and F9 change set.

No findings.

- **F8 twin sites:** `launchConfigDir` (`accountenv.go:342`) now refreshes the hub candidates the way `writeSettledRow` does (`accountrow.go:120`). `accountreserve.go:52` and `launchroom.go:91` already refresh before their ledger locks. Every other `judgeAccounts` caller keeps its refresh. `pickRow` is reached only through `decideRow`, whose two callers both refresh first, so no caller loses a refresh.
- **F8 comments:** the `writeSettledRow` and `judgeStoredAccounts` comments match the code. The `judgeAccounts` doc comment and its "It first takes a reading itself" sentence still hold.
- **F9:** the new comment lines sit under the test's doc comment, and `tiergate.Require(t, 3)` is unchanged.

Further tool calls:
1. `grep -rn "refreshStaleReading\|judgeAccounts\b"` over non-test `.go` and `.md` files: to find twin refresh and judge sites and any prose naming them, since my context held only the changed files.

Created no throwaway repositories.
