---
round: 1
focus:
  - "internal/termwindow/termwindow_integration_test.go, TestAttachLine_EndsOrKeepsTheShellByAttachStatus: does moving t.Parallel() after the stub writes leave no window in which another goroutine forks while a stub is open for writing, including other top-level tests in the package that fork bash?"
  - "Same test: does each subtest still use its own case's dir and stub after the refactor (loop-variable capture of dir, stub and tt, the dirPresent branch, the stub(dir) argument), and does every case still check what its name states?"
  - "Commit 543cd295f: does the Root-Cause trailer name the defect the diff removes, and does the commit body claim anything about the flake's cause or its being fixed that the diff does not bear out?"
  - "Test economy: the decision record says no test seam exists, so check that the diff adds no test and no loosened assertion, and that the casePaths helper type is no more machinery than the fix needs."
---

Single-file test change: `t.Parallel()` moves from the top of the test to after the per-case stub setup.
