```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F2: the search for `registered_accounts.` followed by `%`, `{`, a digit or `<` in non-test Go files under `internal` and `cmd` finds no match. The edited `CheckAccountNumber` line was the only site.
- F1: left unchecked. It is a decision-class finding that the parent holds, and it is not part of this fix.

Tool calls:
1. `grep -rnE` for the hand-spelled key literal in non-test Go files under `internal` and `cmd`. My context did not hold a repository-wide search for it.
