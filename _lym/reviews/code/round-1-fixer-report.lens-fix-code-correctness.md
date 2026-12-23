```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the round's fix changes (the `walkFlow` refusal and phase handling, the two lock checks, the added rows, the description's figures).

no findings

- `walkFlow` drops the phase of a failed read and keeps one that stood before, as the engine's `runRule` does. No walk rule on these paths rereads in a way that trips the new `onRead` checks.
- The F1, F2, F3, F5 and F6 tests each failed with their defect in place, as did the refusal half of F7, and the production files are restored.
- The phase-drop half of F7 has no red check. No existing walk fails a read whose phase a rule then tests for, so the fixer-report should say it was not red-checked.

Tool calls:
1. `git diff 1eabf51a1 --stat` and a grep of all `_test.go` files for the unwire fields: my context had searched only some directories for the F8 claim, and had no file list of the whole fix.
