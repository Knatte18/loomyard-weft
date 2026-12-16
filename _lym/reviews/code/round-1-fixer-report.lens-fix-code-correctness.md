```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

**MEDIUM: the suffix rule in `runNeed` hides a branch whose slug the ledger holds exactly.**

- **Changed text:** `internal/fabricengine/cleanuporiginonly.go`, `runNeed`: `if !running { for run, standing := range runs.origin { stands = stands || standing && strings.HasSuffix(warpBranch, run) } }`.
- **Concrete case:** origin and the local board both hold `flaky-tests` (done, owned here) and `tests` (running). Origin alone holds `flaky-tests-weft`.
- **What happens:** `running` is false and `held` is true. `HasSuffix("flaky-tests", "tests")` is true, so `stands` is true. The leftover gets no entry, is never listed or swept while `tests` runs, and nothing says why.
- **Why it is wrong:** the rule exists to catch another machine's unstripped prefix. A slug the ledger holds needs no such guess, so this is the kind of leftover the change is meant to list, silently missing.
- **Fix:** guard the loop with `!held` instead of `!running`. A running slug is always held, so exact matches behave as before. F1's case, `bob-left` with no such entry, is still caught. The integration case `bob-adopted` has no entry, so it still passes.
- **Related:** the loop also hides a branch with no entry at all, such as `fix-tests` while `tests` runs. That follows F1's proposed fix, so I don't count it separately.

I found no other correctness defect by reading these paths:

- the slug cut in `OriginOnlyBranches`;
- the `RunHere` entry and its exclusion from `candidates()`;
- the re-read under the teardown lock, including its failure path;
- the empty-ledger and local-ledger errors;
- the `ArchiveTag` removal for pending entries.

I saw no consumer of `Skipped` entries that the new meaning breaks. I ran no tests.

Tool calls:
1. `git grep` for callers of `CleanupEntries`, `Cleanup` and `SkippedReason`: my context did not show who else consumes skipped entries.
