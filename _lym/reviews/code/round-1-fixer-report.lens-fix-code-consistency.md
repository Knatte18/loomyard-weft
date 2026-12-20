```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 and F2 changes against their surroundings.

**Sets left unchecked:** none.
- F1: in `internal/verifytree`'s tests, every step that has a later step on a shared scratch repo checks `t.Run`'s result, including the crash table at `verify_crash_integration_test.go:59`. The new doc comment sentence matches the one at `verify_integration_test.go:597`.
- F2: the wall-time sentence was the summary's only comparison of times.

**Findings**

- **LOW**, `_lym/landing/summary.md`, the `TestVerify_ReadsTheRunnerCrashAndTimeoutLines` bullet: it wasn't updated with F1's new behaviour.
  - The bullet ends "Each row's command fails, so it writes no record and leaves the tree clean, and the next row starts from the same state."
  - The twin bullet for the pause table ends "and a failed row ends the test", which is now true of both tables.
  - A reader could infer that the crash table runs on after a failure. Nothing in the bullet is false.

**Tool calls**
- One `grep` of `internal/verifytree/*_test.go` for `t.Run(`, `newScratch(` and "a failed row/step", to rerun F1's search. My context held only some of those test files.
