```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens on the change set, which narrows the test's wording assertions to "Never commit" plus the absence of "Commit each one".

**Findings**

1. **LOW**: `_lym/landing/summary.md:13` is now stale.
   - It says the test "checks that the gate fails naming the file, asks the lead to put the file back and never commit, and does not ask it to commit."
   - After commit `e67e54dd3`, the test no longer asserts "a.txt" or "put each changed file back". It asserts only that `Passed` is false, that "Never commit" is present, and that "Commit each one" is absent.
   - The "naming the file" and "put the file back" clauses no longer match the test.
   - Fix: reword line 13 to match the narrowed assertions, then run `lym loom validate-description`.

**Checked, no finding**
- The file header comment in `entries_describe_integration_test.go` ("the row's clean entry must ask it to undo a stray edit") still holds.
- The `strings` import is still used.
- The `Loosened-Check` trailer matches the dropped assertions.
- `entries_describe.go` was restored, and `git diff` showed only the test file changed.

**Calls made**
- `grep` on `_lym/landing/summary.md` for the dropped wording, because my context did not hold that file.

No throwaway repositories created.
