## Goal

````markdown
## Seen (tidy, 2026-12-06)

`lym gate test --gate upkeep` fails in guard tier1:

```
github.com/Knatte18/loomyard/cmd/lym TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain:
  cmd/lym/testonlycode_linux_test.go:100: stale allowlist entry "internal/shortcutcli.Load" matched nothing; remove it
```

Likely cause: `area-boot-on-lyt` (b3486264d) changed `shortcutcli.Mount` to take a predicate, so `Load` is now reached from a main or is gone.
The fix is to remove the entry from the allowlist in `cmd/lym/testonlycode_linux_test.go`.
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): No test seam: the defect is stale data in the guard test itself

Decision: Delete the stale internal/shortcutcli.Load row from testOnlyCodeAllowed in cmd/lym/testonlycode_linux_test.go; no production code changes, so no red-first test.

Rationale: b3486264d made Load reachable from main through exemptOverAreaHub; the guard test failing on the merge base is the red evidence.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
