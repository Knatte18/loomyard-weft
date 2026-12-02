# areaengine: drop Scope until the supervisor that makes scopes lands

`internal/areaengine.Scope`, the builder of a per-process area scope name, had no caller in any main package.
No area starts yet and `lym area start` is not built, so only its test used it.
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) failed on it, flagging `internal/areaengine/area.go` as test-only production code.

This change deletes `Scope` and the `strconv` import it alone needed.
`TestScopeNames` is reduced to `TestSupervisorScope`, which keeps the check of `SupervisorScope`'s name and drops the pane, run and attach cases that only exercised `Scope`.

## Design decisions

- `Scope` is removed rather than given a caller now.
  The supervisor that makes scopes will need it when it lands.
- `ScopeKind` and its `KindPane`, `KindRun` and `KindAttach` constants stay; this change does not touch them.
- `SupervisorScope` and `IsScopeOf` are untouched.

## To check by hand

- Run `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym/testonlycode_linux_test.go` and confirm it passes.

## Merge danger

**Door:** two-way
**Blast radius:** areaengine
