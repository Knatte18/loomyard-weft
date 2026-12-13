```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F2–F4 code changes.

no findings

- **F2 (`fillFromTranscripts`)**:
  - When the main transcript has usage, the model is picked before the forks' counts are merged, so the result matches the old behaviour.
  - When only a fork carries usage, `dominantModel` runs over the merged counts, which are non-empty once the `len(sessionTallies) == 0` return is passed. The record then names the fork's model.
  - A locate or read failure returns before any of this, so the record keeps `end.Model` as before.
- **F3 (`SubagentRole`)**: `("", false)` gives `fork`, `("", true)` gives `subagent`, and a named role keeps its suffix. The one caller the parent's `internal` grep showed stores the string as is.
- **F4**: the help text changes only where a line breaks.

The fix added no tests, so there is none to check against its defect.

Tool calls: none.
