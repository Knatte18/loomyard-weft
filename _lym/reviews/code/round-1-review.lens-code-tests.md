```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

- The attach-line stubs are written before any sibling subtest forks, so a stub's exec cannot fail with ETXTBSY. The change is in `TestAttachLine_EndsOrKeepsTheShellByAttachStatus`, `internal/termwindow/termwindow_integration_test.go:144-160`. Nothing pins it, and nothing needs to. The change is a test's own scheduling, not production code. If it broke, the result would be a flaky gate, not wrong code landed, lost data or a corrupted record or run state. The decision record also states that no deterministic test can reach the race ("No test seam", `_lym/discussion/decision-record.md`). Not a critical behaviour, so the missing test is no finding.
- The window line's behaviour: exit 0 ends the window, a non-zero status prints and ends or keeps the shell, and a directory removed during the wait ends the window. This is still pinned by the four existing rows of `TestAttachLine_EndsOrKeepsTheShellByAttachStatus`, `termwindow_integration_test.go:110-142`. The assertions at `:175-180` are unchanged. Each subtest gets its own `dir` and `stub` through `paths[i]`, and `tt` comes from the same index (`:162-169`). So every row still checks what its name says.

**Findings**

None.
- The diff adds no new test.
- It splits no test and adds no narrow test that a broad one could hold.
- It removes or widens no assertion, tolerance or limit. The 30 s timeout, `waitPolls` and `pollInterval` values are unchanged.
- It adds no assertion on static prose.

**Tool calls:** none.
**Throwaway repositories:** none.
