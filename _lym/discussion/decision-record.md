## Goal

```markdown
## Seen (rename-jacquard-to-arras merge fixer, 2026-12-05)

The upkeep guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` fails on main since `bc2cee2e2` (`area-enabled-switch`):
`internal/areaengine.AreaFile` (`area.go`) is reached by no main, only by tests in `internal/hubregistry` and `internal/creelcli`.

## Idea

Move `AreaFile` into the tests that use it, or route the production caller that should use it through it, so the guard passes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
