```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (the `anchorFake` seams, the new failed-step subtest and the two new `TestRemover` rows).

no findings

Traced by reading, with no tool calls:

- **`PassInFlight` and `ViewActions` in the fake:** with `passPolls` 2 and `viewPolls` 1, readings 0 and 1 see only the pass, reading 2 sees only the view action, and reading 3 sees neither, so the list holds three waits. Dropping either check in `moveAnchor` changes that count. The other subtests leave both fields at 0, so their behaviour is unchanged.
- **Failed pass read and failed dobby end:** `fail` finds the record standing and wraps the cause with `%w`, so `errors.Is` holds and `apply` is never logged. With either error ignored, the move runs to `apply` and the row fails.
- **Failed parent lock:** the row passes with the code as it is. With the error ignored it fails through a nil-`release` panic, which also ends the test binary, but the defect still cannot pass.
- **The two ended rows:** `removeVerdict` gives `ended` from the report entry, and from the local `done` reading for a gone worktree. The request matches field by field, and dropping the `EntryEnded` condition in `run` fails both rows.
- **Callers:** no production signature or behaviour changed.
