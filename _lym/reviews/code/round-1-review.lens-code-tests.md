```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it**

- The diff adds no behaviour that breaks a record, loses data or lands wrong code. Its one change is a `testOnlyCodeAllowed` entry, `internal/boardengine.planHoldWrite` (`cmd/lym/testonlycode_linux_test.go:56` on the diff's side). The guard now admits that function.
  - **Test that pins it:** `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go:115-130`).
  - If the entry were missing, its `t.Errorf` at line 127 fails.
  - If the entry went stale, for example because a main came to reach `planHoldWrite` or the function was removed, `allowed.RequireNoStale(t)` at line 129 fails.
  - So the entry is pinned in both directions. This is not a critical behaviour in the rubric's sense anyway.
- `planHoldWrite`'s own decision logic is unchanged by the diff. It stays covered by the tier0 table in `internal/boardengine/ownerplan_test.go:630-663` (the `WriteHold` subtest, which calls `planHoldWrite`). It is also covered end to end through `WriteHold` in `internal/boardengine/holdwrite_integration_test.go:150-161`. I take both from the grep output in my context.

**Narrow tests the diff adds:** none. The diff adds and changes no test function, only a data row in an existing table.

**Findings:** none.

**Tool calls:** none. My context already held the diff, the guard test, `planHoldWrite` and its callers.

**Throwaway repositories created:** none.
