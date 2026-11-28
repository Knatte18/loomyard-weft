```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed code (the new row `GoneHomeIsForgottenWithNoLandedDesktop`, commit baa8e80db).

no findings

The change is one test row; no production code or signature changed, so no caller is affected.

Trace with the code as it stands:
- Input: `p` = {Home d9, OrderKey 2, LastDesktop d9, PID 1, unsettled}, `placed` "p", `HomeGone` true, `Landed` "", no windows.
- `Worktrees` returns `["p"]` with a nil error, so no entry is dropped.
- `placed.PID == update.PID == 1`, so `SettledBy` becomes 1. `HomeGone` clears `Home` and `OrderKey`. The `Landed` branch is skipped, so `LastDesktop` stays d9.
- `seen`, `sitting` and `disturbed` are empty, so nothing is renumbered.
- The result is {last: d9, settled: true, home: "", key: 0}, which equals `want`.

With the defect in place (the clear moved inside `if update.Landed != ""`), `Home` stays d9 and `OrderKey` stays 2, so `reflect.DeepEqual` fails and the row catches it.

If the `Worktrees` call fails, which this row does not do (`listErr` is nil), no entry is dropped and the result is the same.

Tool calls: none.
