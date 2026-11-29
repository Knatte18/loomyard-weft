```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for consistency with its surroundings.

1. **LOW** — `internal/fabricengine/pendingteardown.go`, the `read` closure in `SettleGonePairTeardown`. It returns bare errors from `inspectPair` and `originPairBranch`, but the type it implements promises otherwise. `internal/fabricengine/executor.go:17-19` says "A read that fails for a field returns a `*fieldReadError`, or several of them joined", and the other verb readers the fix touched (`removeRun.read`, `teardownRun.read`) do. Behaviour matches the base: the error comes back with its chain and is never recorded as a `ReadFailure`, which `SettleGonePair` would not read anyway. Only the stated contract and its sibling readers disagree.
2. **LOW** — `internal/fabricengine/prune_dirty_integration_test.go`, file header. It still says the file "pins Prune's dirty-weft gate" only. The fix moved the ownership-gate coverage into it (the unowned records-named directory and the stray task-path directory) when it deleted the other prune test file, which had described that gate in its own header.
3. **LOW** — `internal/fabriccore/teardownjob_test.go`, file header. It still says it "tests the wording of a teardown's failed remote steps and of a pending teardown", but now also holds `TestSettleGonePair`, the rule for when a record is dropped. The source file's header was updated (`teardownjob.go`) and its test twin was not.

I found no stale references to the deleted tests, the removed `refuseWhenNothingRemains` or the deleted test files under `internal`, `cmd`, `CONSTRAINTS.md`, `docs/modules` or `docs/reference`. Mentions in `docs/benchmarks` are records of a measured run and are left as they are.

Tool calls (3):
- Grep of the whole tree for removed names and helper use counts: my context did not show references outside the files read. The output was too large because of docs and logs, and I used only its preview.
- Grep of tracked files for the same, plus helper use counts and merge-probe and `fieldReadError` wording: to narrow the first search. Its reference half failed on a pathspec; the helper counts showed no helper left unused among those checked.
- Grep of source and docs for the removed names: to redo the failed half; no matches.
