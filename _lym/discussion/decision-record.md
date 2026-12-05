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

### Added after Discussion (parent, 2026-12-05): No test seam: the unchanged dead-code guard is the failing test

Decision: The bug's failing test is the existing guard TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain in cmd/lym, which fails on the base and passes after the fix; the diff adds no copy of it, and red-first finds no failing changed test.

Rationale: The guard already reproduces the bug at tier 1; a new test that fails on the base could only duplicate it.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
