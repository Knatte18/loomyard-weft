```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1–F5 (commit a3f9a0feb).

no findings

- `CheckForeignDependency`: its one caller passes `!filing`. A local slug returns before any lookup. A malformed value, an unlisted hub, a board that does not read and a missing slug each return `foreign` true with an error. With `requireEntry` false, it returns after the hub lookup.
- `RecheckBoard`: both of its `Board(true)` paths use only the `foreign` bool, so they read no other hub's board. The board write's own `Check` in `raddlefile.go` leaves `ForeignDependency` nil and uses only `Failures`, so it behaves as before.
- New test row: it asserts both `Landed` and `Dropped`, so removing either skip fails it.

One note outside my lens: if a done entry was pruned and this board never recorded it as done, the part now files with a wait marked "gone". That wait stands until `lym board set-deps` drops it. This is conservative, but the fixer-report should not say the filed wait counts as met.

Tool calls: none.
