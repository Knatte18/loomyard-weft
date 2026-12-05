## Goal

```markdown
## Seen (board tidy 20261205T190407Z)

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (tier1, `cmd/lym`) fails on main since `language-table-farm` (`83bdab2c1`) landed:
`langtable.ToolchainKinds` and `langtable.DependencyKinds` (`internal/langtable/langtable.go`) are reached by no main package.
Only the registry coverage tests in `internal/farmlisten`, `internal/farmserve` and `internal/farmwire` call them.

## Idea

Give those coverage tests their list of kinds without a production function no main reaches,
for instance from a test helper beside the tests, or by having a production path that does run use the lists,
so the dead-code test passes on main again.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No test seam: the regression test is the existing reachability guard, changed through its allowlist only

Decision: No new test is added. TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain (cmd/lym, tier1) fails on the merge base and passes with 1a545fd3f, where the parser resolves kind names through the langtable kind lists; the change touches that test's file only in its allowlist testOnlyCodeAllowed.

Rationale: Reachability from a main is observable only through that whole-module guard, so a new test would duplicate it, and editing the guard's body to trip the red-first gate would game it.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
