```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round's code changes.

no findings

Traced:
- **`TestTreeBoundServesAsksInTheOrderTheyWereMade`:** with the ordered hand-out, the one-unit ask can't be served before the two-unit ask releases. Without the ticket check, it is served first, so the test is deterministic both ways.
- **`TestPlaceRun_ABarredRun...`:** a barred `placeRun` returns before it touches `location` or the pool's contents.
- **`TestRunFarmAttemptJudgesOnTheCallersSide`:** `DependencySource.Archive` returns early on an empty `missing`, so nothing spawns.
- **Removed fallback fields and attempt rows:** no remaining user is broken.

Throwaway repositories: none.

Tool calls:
- `grep` of `DependencySource.Archive` in `internal/farmlisten`: my context didn't show whether an empty archive starts a program, which the new test's "Nothing is spawned" header depends on.
