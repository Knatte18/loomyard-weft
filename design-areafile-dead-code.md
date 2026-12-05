# areaengine.AreaFile is reached by no main and fails the dead-code guard

`areafile-dead-code` · Task · bug, config · draft

Depends on: [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md)

## Seen (rename-jacquard-to-arras merge fixer, 2026-12-05)

The upkeep guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` fails on main since `bc2cee2e2` (`area-enabled-switch`):
`internal/areaengine.AreaFile` (`area.go`) is reached by no main, only by tests in `internal/hubregistry` and `internal/creelcli`.

## Idea

Move `AreaFile` into the tests that use it, or route the production caller that should use it through it, so the guard passes.