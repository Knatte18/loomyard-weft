```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 and F2 fixes cover every member of their sets.

Findings:

- **LOW**: `internal/shuttleparity/seats_test.go:99,114` and `tools/tokencount/reads_test.go:27` still hold the literals `.claude-account1` and `.credentials.json`.
  - These are other sites of the F2 literal set; the review named only the battencli and loomcli sites, so they are not covered.
  - `seats_test.go:114` also seeds `{}` in a credentials file, which is the F1 set.
  - Both may need a different account layout than `SeedLoggedInAccount` provides.
  - `internal/claudecli/operator_test.go:76` and `internal/shuttleengines/shuttleengines_test.go:373` use `.claude-account3` and `.claude-account2`. They are other account numbers, so they are not members of the account-1 set.

- **No finding** inside the review's own sites. After the fix, `.claude-account1` and `.credentials.json` no longer appear in `internal/battencli` or `internal/loomcli`.

Not checked: F3 and F4 are single-site findings, not sets. I did not search for other `TestMain` seed-failure paths that skip `lymtemp.Remove`.

Calls made, 2 of 6:
1. `grep` for the two literals across `internal`, `cmd` and `tools`. My context held only the files the review named.
2. `grep` over test files for other credentials seeding. It checks for sites that build the path from constants and so miss the literal search.

No throwaway repositories created.
