```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests one broad test could hold.

**Per critical behaviour, the test that pins it**

- `llmkit.Claude` skips, with a reason naming the override variable and `claude`, when neither the variable nor `PATH` gives a path. Pinned by `TestClaude` row `neither skips` (`internal/testkit/llmkit/llmkit_test.go:69`). It asserts the exact reason against a literal, not the code's own format string, and checks that the returned path is empty.
- `llmkit.Claude` prefers the override variable to the `PATH` lookup, and otherwise uses the `PATH` lookup. Pinned by `TestClaude` rows `override wins over PATH` and `PATH lookup without override` (`llmkit_test.go:67-68`). The diff leaves these unchanged.
- No real skip event leaves `TestClaude`, which is the fix itself. No test pins it: reverting to a real inner-subtest skip would still pass the gate. This is not a critical behaviour under the lens, though. A break only sends a farm run back to the local machine and costs time. It lands no wrong code, loses no data and corrupts no record or run state. So it is no finding.
- The farm's missing-program skip check still counts a real skip for a missing program. The diff does not change it (`internal/gatecli/counters.go:451` `observeTest`), so the gatecli tests that already exist keep covering it. Nothing new here.

**Narrow tests**

The diff adds no new top-level test. The changed case stays a row in the existing table-driven `TestClaude`, and `claudeRecordingSkip` is a test helper. No finding.

**Findings**

None.

**Tool calls**

None. The inherited context held everything the lens needed.

**Throwaway repositories created**

None.
