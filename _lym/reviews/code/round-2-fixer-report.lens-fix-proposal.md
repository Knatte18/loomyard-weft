```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F28, F29 and F30, which the fixer applied as proposed.

no findings

- **F28:** the field names in the recorded run `3e269ffe3222` match what `query.js` emits for every line kind, including the nested tile and rect keys. Comparing names therefore raises no false mismatch. The recorded kscreen outputs hold `name`, `enabled` and `priority`. This is by reading only, since the tier3 test was not run.
- **F29:** each hanging read ends on `callTimeout`, and the fake clock reaches the unload deadline after a bounded number of 20 ms reads. `DeadlineExceeded` can only come from the load-state read, which `LeftoverScriptError` wraps.
- **F30:** `lymcwd.Getwd` returns `os.Getwd` unchanged, so the relative-directory row behaves as before.

Tool calls:
- I counted the field names per line kind in `neve-query/journal.txt`, because the recording was truncated in my context.
