# Drop the stale shortcutcli.Load row from the test-only code allowlist

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed on `main` with
`stale allowlist entry "internal/shortcutcli.Load" matched nothing; remove it`.
Commit b3486264d added a production caller of `shortcutcli.Load`, `exemptOverAreaHub` in `cmd/lym/main.go`,
so a main package now reaches the function and its allowlist row no longer matches anything.
This change deletes that row from `testOnlyCodeAllowed` in `cmd/lym/testonlycode_linux_test.go`.

## Design decisions

- No production code changes and no new test: the defect is stale data in the guard test itself.
  The guard failing on `main` is the evidence of the defect, and the same guard passing with the row removed is the evidence of the fix.

## Merge danger

**Door:** two-way
**Blast radius:** tests
