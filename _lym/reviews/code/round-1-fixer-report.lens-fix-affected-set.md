No findings.

- F2: sites claiming a one-slug listing reads only that slug's tags are `landed.go:60`, `doc.go:208` and the `landed_test.go:107` row name; the first two are fixed and the row name holds.
- F3: every non-test `joinOnly` site was listed; the docs of `Compute`, `readLandings` and `selectRuns` now carry the exception.
- F4: the claim was in the one doc of `earliestLanding`, now qualified.
- F1 is a decision finding, left to the parent and not checked.

Tool calls:
1. grep for the "reads only that slug" wordings.
2. grep for `joinOnly` in non-test Go files.
3. Read `internal/reportcli/landed.go:85-104`.
