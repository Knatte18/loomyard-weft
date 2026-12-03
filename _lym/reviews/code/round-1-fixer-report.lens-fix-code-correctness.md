```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the F3, F4 and F5 fix change set.

The change set adds or changes no function, branch, signature or test assertion. F3 edits a comment, F4 a table cell, and F5 the change description. So there is no caller or new test to check.

- The F3 comment matches the code: `Handle` and `Created` are both ignored in the `cmp.Diff`, only `Created` is compared against `EntriesCreated()` in the loop after it, and nothing checks `Handle`.
- The F4 row breaks no code.

**LOW**: `_lym/landing/summary.md`, the `dobbyintake.go` bullet, "otherwise it returns what it did".
The reorder changes two other results, both visible from the `git diff main...HEAD` of `unrecordedOpenIssues`:
- When both the board load and the GitHub read fail, the old order returned the board's `store.Load()` error, and the new order returns the `ReadOpenIssues()` error.
- The race also runs the other way: a record removed from the board while the GitHub read runs was still excluded by the old early snapshot, and the new order lists that issue. This assumes the board has a writer that drops a recorded issue, which I did not verify.

Both are narrow, and neither is a code defect. Wording such as "what the board records is now read after GitHub, so a record written or dropped during that read counts" would hold for both directions of the race.

No tool calls made.
