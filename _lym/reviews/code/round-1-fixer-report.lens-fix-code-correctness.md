```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix commits for F1–F4 and the `summary.md` edit.

no findings

- **F1:** On a success envelope, `decodeEnvelope(t, []byte(out))["message"]` yields a string that compares correctly with `tt.wantResumeMessage`.
  - Stray output fails the test through `t.Fatalf`, and a missing `message` key fails it through `t.Errorf`, so neither passes silently.
  - A non-zero exit stops the row before the decode.
  - Each row's expected string matches its `resume.go` branch. A resume that did nothing would print neither, so the assertion catches the defect.
  - Both rows passed on the tier-2 run.
- **F2:** `readRunStatus` keeps its signature, and its only caller is in the file it moved back to. It does not collide with the `loomCLI.readRunStatus` method. The imports in both files are still used, and the tier-1 test compiled and passed.
- **F3:** The new header is accurate, since the helper file holds no test function.
- **F4:** The `t.Fatalf` verbs still match their three arguments. The reworded doc comment holds for both the default and the raised startup window.

Further tool calls: none.
