```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix's change set.

**no findings.**

What I traced:
- **`PrimeCodeRefusalStands`:** only code-side, non-owed records now reach the early return. A detached HEAD with only owed records answers `false, nil`, and a failed list or branch read still returns its error. `RefusedPushStands(codeRecords, "", branch)` cannot match through the empty records branch, because only `RepoCode` records are passed. Its one non-test caller (`internal/runpusher/targetreads.go:111`) takes the same signature.
- **`weftLiveness`:** back to `{live: localExists}`.
- **Removed delegates and aliases:** each call site now makes the same core call with the same arguments. Vet and tier 0 and tier 1 passed on the final tree.
- **Added and restored tests:** the red-check output shows them failing with the covered code broken. This includes the new corrupt-blob subtest and the added Healthy assertion. The corrupt-blob subtest also fails if the corruption step itself errors, since the returned error then lacks `read notes/old.md`.

One note, already known to the parent and not a finding against HEAD: commit `6975a3b4f` (the F4 commit) carries the deletion of `recordslive.go` while `remoteleftover.go` still calls it until `86bcf2fda`, so that intermediate commit does not compile.

Stale-name search: the only hits I saw in the preview are in historical records under `docs/benchmarks` and `docs/research`. I did not read the rest of that output.

Tool calls:
1. Read `RefusedPushStands` and `IsOwedClass` and listed their callers, plus a name search that failed on a bad pathspec: my context lacked both definitions.
2. Reran the stale-name search over tracked files outside `_lym` (output truncated): the parent's search covered only Go files.

I created no throwaway repository.
