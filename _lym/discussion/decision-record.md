## Goal

```markdown
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (cmd/lym/testonlycode_linux_test.go:98) names dead code:

`internal/hubevents/event.go:126:6: internal/hubevents.WebLogFilePath is reached by no main package of the module`

Only tests call it (internal/hubevents/hubevents_test.go, internal/shuttlecli/hookweb_test.go).
It came with `area-web-hook-log` (fefb80ffb).
Remove the function with the tests that test only it, move it into a _test.go file, or give it its first production caller.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): No test seam: dead code removal

Decision: The fix removes the unreached hubevents.WebLogFilePath. The existing upkeep guard TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain is the bug's test: it fails on the merge base and passes on the head. No new test is written.

Rationale: Dead code has no seam a new test could reach; the reachability guard already pins it.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
