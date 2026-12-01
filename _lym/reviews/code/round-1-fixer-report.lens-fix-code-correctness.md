```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 rename (`swapPushRecorder` to `registerPushRecorder`, `SwapPushRecorderForTest` to `RegisterPushRecorderForTest`) through the fix-code-correctness lens.

No findings.

- The commit changes 6 files, 24 lines in and 24 out. Apart from the renamed identifiers, the only changed line is the `pushRecorder.Err` comment, which now reads "Err is returned for each recorded push, nil unless a test sets it."
- Behavior is unchanged: a call such as `RegisterPushRecorderForTest(t, root)` still runs the same body, which registers the recorder under `root` and its link-resolved spelling and drops it on cleanup.
- Every caller is renamed. The earlier grep for the old names, including the "swapped push seam" comment, found nothing left under `internal/`, and `go vet ./internal/fabricengine` passed.
- The `lym gate test ./internal/fabricengine` run passed tier0 (643 passed, 0 failed, 389 skipped). The skipped tests are likely the integration-tagged ones, so tier0 did not run the renamed call sites. I take `go vet` as the compile evidence for those files.
- The fix adds no test and changes no assertion, so there is nothing to red-check.

Tool calls beyond the context:
1. `git diff HEAD~1 HEAD --stat` piped through a filter for lines that are not renames. I wanted to confirm the commit holds nothing but the rename and the comment edit, and my context had only the edits, not the committed diff.
