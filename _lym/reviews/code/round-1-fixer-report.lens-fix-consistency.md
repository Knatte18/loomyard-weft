```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- **Farm-host assertions:** every other `Host` assertion in `farmrun_integration_linux_test.go` (lines 353, 387, 778, 806, 939) already prints the gate call's output. The F7 change in `farmroute_integration_linux_test.go:262-263` now matches them.
- **`holdHeavyTree` placements:** F1, F5 and F6 add calls that match the existing ones in `farm_integration_linux_test.go:214`, `pair_integration_linux_test.go:62,115` and `test_integration_test.go:395,2826`.
- **F6 nesting:** the nested-holder rule at `heavytree_test.go:51-60` returns early when a test or its enclosing test holds units. So the later `newFarmRig` call takes nothing, and the 4 units held stay within the 6-unit bound.
- **F8:** `waitFarmStatus` keeps the 30 s deadline and 10 ms tick of `eventually` at `test_integration_test.go:507-515`.
- **Similar timed windows:** I did not check whether another subtest starts a clock before its first `startGate`. The review named only the one at `detachfront_integration_test.go:561`.
- **Scope:** I did not read the `_lym/landing/summary.md` text behind F2 and F3, since those findings are `decision`-class and out of the fixer's scope.

Tool calls:
1. Grep for `holdHeavyTree`, `newFarmRig`, `call(`, `.Host` and `eventually(t`: to find twins of the changed sites that my context lacked.
2. `sed` spans of `farmrun_integration_linux_test.go` and `heavytree_test.go`: to check the other farm-host assertions and the holder rule, which my context did not show.
