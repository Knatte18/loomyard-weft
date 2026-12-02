# areaengine.Scope is reached by no main package

`areaengine-scope-unreached` · Task · enhancement, creel, cwd · running · Code-Burler-Review

## Seen (2026-12-01)

`lym gate test --gate upkeep` fails `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go:97`):

```
internal/areaengine/area.go:75:6: internal/areaengine.Scope is reached by no main package of the module -- a function only tests call lives in a _test.go file or a test-support package, never a production file (see `PATTERN-test-only-code`)
```

`area-creel-identity` landed `areaengine.Scope`, the builder of a per-process area scope name, before any caller exists:
no area starts yet, and `lym area start` is not built.

## Idea

Remove `Scope` and the tests that test only it, or give it its first caller when the supervisor that makes scopes lands (`area-seccomp-core`).
