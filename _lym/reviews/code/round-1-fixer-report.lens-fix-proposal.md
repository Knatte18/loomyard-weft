```yaml
lens: fix-proposal
outcome: reported
```

Task: I checked, through the fix-proposal lens, whether the review's proposals that the fixer carried out are wrong or break something.

1. **MEDIUM**, `lymnet/farmserve/units.go`, the new `NeedDaemonReload` reload in `Keep` (F8): the proposal closes the failed-reload hole only when `Keep` runs again. The start path the finding names is still open.
   - `UnitStarts.OwnUserServer` never calls `Keep`. It reads `state` through `unitState`, adds `AheadOfUnitFlag` whenever `s.Units.limitsSwap(...)` finds `MemorySwapMax=0` in the file, then calls `s.Units.Start` (`lymnet/farmserve/unitstarts.go:96-102`).
   - Case: an older unit without the limit is loaded, `lym peer start` writes the new file, and `daemon-reload` fails. The next farm start through `UnitStarts` skips the swap probe, starts the old loaded unit and reports success.
   - `state.NeedDaemonReload` is already in hand there and ignored. Requiring `!state.NeedDaemonReload` beside `limitsSwap`, or reloading before the start, would close it.

2. **LOW**, `lymnet/farmserve/units.go`, `State` now asks for `NeedDaemonReload` (F8): the systemd recordings were left behind.
   - Each `show` recording in `lymnet/testkit/farmkit/testdata/systemd.txt` still records `--property=LoadState,UnitFileState,ActiveState` and holds no `NeedDaemonReload` line.
   - The stand-in therefore always reads it as false, so no test reaches the new reload branch or the `"yes"` parse.

I built no breaking case for the other proposals carried out (F1, F2, F3, F4, F6, F7, F9, F11, F12, F13). For F12, the server's socket now sits in the status directory, not the install directory, so dropping the short-path sentence holds.

Tool calls:
1. Read `unitstarts.go`, the `Keep`, `Start` and `Restart` callers and `peercli/start.go`, because the start path behind `limitsSwap` was not in my context.
2. Searched the test kits and `farmserve` for where the server socket lives, because my context did not show whether it is still under the install directory (F12).

I created no throwaway repository.
