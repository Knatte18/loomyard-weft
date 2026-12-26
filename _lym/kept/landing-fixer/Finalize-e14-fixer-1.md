verdict: fixed

## Parent changes

## Fixes

- `52ba2d77a` — fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: `pattern/PATTERN-fabric-boundary.md` was 10518 bytes, 278 over its 10240 byte cap, and is now 10228. Only this branch's secret-check bullets were shortened; the rules, the `PushArgs` exception and the `AllowPush` bound stay. The detail taken out stands in the doc comments of `PushArgs` in `internal/gitrepo` and `SecretFileError` in `internal/fabriccore`. No test changed. `lym gate test --tier 0 --tier 2 ./internal/pattern` passed all 104 tests; no other package was run.
