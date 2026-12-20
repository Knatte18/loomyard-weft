```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff (run each added or changed function and branch with a concrete case).

**Production code**

| Function or branch | Case run | Result |
|---|---|---|
| `DecideSharedType` | counting kind with 0, 1 and 2 projects; non-counting kind with 2 | correct; matches the old condition |
| `DecideFilteredShare`, `Whole` | whole share, nil modules | Kept; correct |
| `DecideFilteredShare`, `NoTests` | with and without a shared build | Kept / Empty; matches the old emptying in `narrowTiersByDir` |
| `DecideFilteredShare`, keep branch | zero modules, no `{filter}`, no filters, a class selected | Kept; correct |
| `DecideFilteredShare`, no class selected | with and without a shared build | NoTest / NoTestEmpty; correct |
| `shareUnderTierFilter`, facts now read unconditionally | whole or no-test share (nil modules); no filters (`andFilters` returns `""`); non-dotnet modules (no terms, so `project` is never dereferenced) | correct; no new panic or side effect |
| `shareUnderTierFilter`, outcome switch | each of the four outcomes | same returned share and same stderr line as before |
| `narrowTiersByDir` | shared-type share, then the per-tier filter | correct |

I found no `Whole &amp;&amp; NoTests` producer, so the changed precedence between those two is unreachable.

**Test code** (shared state, env, ordering, row isolation, dereferences)

| Changed code | Case run | Result |
|---|---|---|
| `TestCallRefusals` | capped rows using `t.Setenv` beside parallel rows | correct |
| `TestCounters` boundary rows | started and replaced invocation order | correct |
| `TestListener` | each `call` kind; pending, connected and no-listener rows | correct |
| `TestPlacement` and its arrange helpers | request counts, serial throttle row, barred, held and halted rows | correct |
| `TestCardPackageReach` | stderr and want type per row | correct |
| `TestReadResultFiles` | empty path, missing directory, JUnit error row | correct |
| `TestGateTest_LiveFlowsOverOneHub`, moved steps | heavy-tree units (the parent's hold covers subtests), Windows skips, sequential and parallel sub-steps | correct |
| Front life-cycle outside-a-hub subtest | own worktree and cleanup | correct |
| `TestPeerLinkFlows` | record and keys left by the one `stayWithNoFarm` step before `startFarm` | correct; `startFarm` rewrites the keys it needs |
| `TestGreenRunRecordPass` | parallel rows over one repository, each with its own record files | correct |
| `TestGateRedFirst`, `TestFarmPair`, `TestGateTest_PackageBudget` | added `writeTest`; the `alice` refusal; short-circuit before `[0]` | correct |
| `TestCompute`, `TestReportReads`, `TestArchivedRecords` | loop-variable capture, per-row worlds, `w.t` use | correct |
| `taggedRun`, `fullRun`, migrated `landedRun` callers | argument order with and without extra files and batten snapshots | correct |
| Cost and fixer tables | `live`, `since` default, `check` replacing the cell assertions | correct |

**Findings:** none.

Tool calls:
1. Read `andFilters`, `testFilters`, `takeCallerFilters`, `sharedTypeShare` and `dotnetShare`: the context lacked their bodies, which `shareUnderTierFilter` now reaches on more paths.
2. Read `holdHeavyTree` and the tail of `TestGreenRunRecordPass`: the context lacked the nesting rule for the moved subtests and the code after the now-parallel rows.
