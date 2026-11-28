```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

no findings

What I traced:
- `TableClasses` (`internal/stopclass/export_test.go`): it returns the keys of `table`, and its order doesn't matter to the one caller. It compiles only into the test build, so no production caller changes.
- Set check in `TestSettle_TableRows`: if a class is added to `table` without a test row, the first loop reports it. If a listed class is missing from `table`, the second loop reports it, and `Settle` would also panic in that row's subtest. The check reads the `tests` slice, so a `-run` subtest filter doesn't skew it.
- `TestLevelAndVerdict_HoldTheirRecordedStrings`: changing `LevelOn` to any other string makes the `"true"` row fail, and likewise for the other five constants. The expected values are literals.
- The `doc.go` and PATTERN edits change no code.
- The gate run on `./internal/stopclass` passed after these edits.

Tool calls: none.
