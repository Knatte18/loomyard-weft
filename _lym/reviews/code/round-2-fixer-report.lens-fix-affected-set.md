```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, run over F8 (the one finding whose premise is a set of callers).

No findings.

F8's set is every path that reaches `pickRow`. The earlier grep shows `pickRow` is called only from `resolveSetting`, which only `decideRow` calls. `decideRow` has exactly two callers, `writeSettledRow` (`accountrow.go:125`) and `launchConfigDir` (`accountenv.go:345`). Each now refreshes before it reaches `pickRow`:
- `writeSettledRow` refreshes at `accountrow.go:120`, before its lock.
- `launchConfigDir` refreshes at `accountenv.go:342`.

The other `judgeAccounts` callers (`accountswitch.go:86`, `accountadmit.go:32` and `:49`, `accountverbs.go:112`, `:172` and `:286`, `accountenv.go:217`) still go through `judgeAccounts`, so they keep their refresh. The `refreshStaleReadings` callers `accountreserve.go:52` and `launchroom.go:91` are untouched.

F9 is a single test file, so it has no set to check. F10 and F11 are decision-class, so I left them unchecked.

Calls made (1):
- `grep -rn "refreshStaleReadings(\|judgeStoredAccounts("` over `internal`, to re-check every refresh site after the split. My context only held the earlier grep for `judgeAccounts(`, `decideRow(`, `pickRow(` and `resolveSetting(`.

No throwaway repositories created.
