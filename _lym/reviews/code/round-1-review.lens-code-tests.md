```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it**

- **No production function is left reachable only from tests.** This is the defect the diff fixes: `LookupWindowPlacement` was reached by no `main`. `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go:98`, cited in the decision record's Goal) pins it and would fail again if a function like this came back.
- **`beam.window_placement` resolves along the chain.** The head's local file beats the beam's worktree file, the beam beats the prime, and with nothing set the template's `""` applies.
  - This behaviour is not new; the diff only changes the call the test makes.
  - The `window_placement takes the nearest value that sets it, else the template's` subtest of `TestLookupTaskSettings` pins it (`internal/dobbyengine/tasksetting_test.go:182-212`).
  - The rows and expected values are unchanged, and the assertion is still exact equality with `err == nil` (`tasksetting_test.go:208-210`), so nothing was widened or dropped.
  - The removed function was a bare call of `LookupWithSource` through `lookupTaskSetting` (`tasksetting.go:264-267`). The test therefore exercises the same code path.
- **A worktree's own files never set `beam.window_placement` for a board entry.** The rows at `tasksetting_test.go:409-420` pin it, and the diff leaves them alone. `readsOwnFiles` in `tasksetting.go:332` enforces it.
- **`lookupAsText`'s `WindowPlacementKey` branch** (`tasksetting_test.go:64-67`) now calls `LookupWithSource` and drops the source, which matches the old behaviour. It is a test helper, not a behaviour.

**Narrow tests the diff adds:** none. The diff adds no test; it only retargets an existing subtest and a helper branch.

**Findings:** none.

**Tool calls:** none. My inherited context already held the diff, the test spans, both lookup definitions and the grep of test uses of the key.

**Throwaway repositories:** none created.
