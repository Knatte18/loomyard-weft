```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that fails if it breaks.

**Behaviours and the tests that pin them**

1. **The ancestry test uses the task head read after the session, not the start head.** Pinned by `TestFixerRun_Outcomes/a remote tip that moved during the session to the fixer's own commit is no push` (fixerrun_test.go:389).
   - The old code queried `f1..head-1`, which is missing from the map, so it ended `pushed` and the row fails.
   - The row `...to the start head under the fixer's commit is no push` (fixerrun_test.go:401) pins it too. Under the old code the query became `head-1..head-1`, and the row's map holds only `head-1..f1`.
2. **The check is ancestry, not head equality.** Pinned by the `...start head under the fixer's commit...` row (fixerrun_test.go:401). The tip is `head-1` and the head is `f1`, so an equality-only check ends `pushed` and fails the row. The row at fixerrun_test.go:413 (`older..head-1`) pins it too.
3. **A tip the head after the session lacks still ends `pushed`, and the halt names that head.** Pinned by the row at fixerrun_test.go:369.
   - It sets `fx.head = "f1"` and expects "the task head f1 lacks after the session" and "check the commits f1..remote-2".
   - A reason built from the start head would say `head-1` and fail.
4. **A deleted ref still ends `pushed`.** Pinned by the row at fixerrun_test.go:424.
5. **The ancestry-error wrap text changed.** Pinned by the subtest at fixerrun_test.go:537, which checks for "whether the task head holds".
6. **A `TaskHead` failure is now read after the session and returns the charged `session.rec`.** It used to be read before the session and returned `rec` before any charge. No test covers it.
   - The fixture's `TaskHead` never fails (fixerrun_test.go:181).
   - A grep of `internal/landingshed/*_test.go` for "read the task head" found no test.
7. **The head is read only when the remote ref moved.** No test covers it. The fixture's `TaskHead` never fails and records no call count, so the old unconditional read would pass every row. This is the summary's "an unmoved ref costs no extra read" claim. It is an efficiency property, not a contract, and I fold it into finding 6 rather than raise it apart.
8. **The doc comments, `doc.go` and the stencil line** are static prose and exempt.

**Findings**

- **LOW, design.** Location: `internal/landingshed/fixerrun.go:189-192`. Summary: the diff moves the `TaskHead` read after the session, and now a failure there returns the error with the attempt record holding the charged turn. No test row drives that path; a broken return, such as the wrong record or a swallowed error, would pass the suite.
  - Evidence: fixerrun_test.go:181, where the fixture's `TaskHead` cannot fail.
  - Evidence: the grep of `internal/landingshed/*_test.go`, which found no test of the "read the task head" error.
  - Fix: add a subtest beside the ancestry-error subtest at fixerrun_test.go:537. A turn moves `fx.remoteTip`, a fixture field makes `TaskHead` fail, and the subtest asserts that the error wraps it and that the record on disk shows `Spent: 1`.

Tool calls:
1. Grep of `internal/landingshed/*_test.go` for a test of the `TaskHead` read failure ("read the task head", `headErr`, `TaskHead` overrides). The manifest held only the fixture's lines 120–219 and 360–560, so it could not show whether such a test exists elsewhere.
