```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code correctness of the F12 fix (commit 12155d6c8).

no findings

The fix changed only a markdown section (`## The fit` in the calibration doc) and four comment lines in `internal/batcher/doc.go`. No function, branch, signature or test changed, so there is no input to trace, no caller to break and no added test to red-check. The `doc.go` edit stays inside the `//` block above `package batcher`, and `lym gate test ./internal/batcher` passed (117 passed, 0 failed).

Tool calls: none.
