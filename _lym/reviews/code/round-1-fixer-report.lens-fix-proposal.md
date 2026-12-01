```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- **F1, F5:** The subtest takes one unit through `holdHeavyTree`. The later `rig.call` or `f.gate` then finds the subtest among the holders in `treeBound.hold` and takes none. If a parent test already holds units, the nested-holder rule makes the new call take none, so it cannot deadlock. F1's hold comes before `started`, and `newDetachRig` runs before it outside the timed window, so the minute bound no longer covers the wait.
- **F6:** Four units fit inside `heavyTreeUnits` (6), so the hold can always be satisfied. Other holders release on their own end and none waits on this test, so it can be starved but not deadlocked. A drains row's `newFarmRig` runs in a subtest of the holder, so it takes none. The hold sits after the table and before `shared := newFarmRig(t)`, so `shared.startFarm` and the rows all run under it.
- **F7:** `stderr` is in scope, since the same case already uses it at lines 249 and 254. The format string has four verbs for four arguments.
- **F8:** The `satisfied` closure keeps the old body, including the `t.Fatalf` on a status error. The loop copies `eventually`'s 30 s deadline and 10 ms tick. `last` is set on every pass and the timeout message prints it. Every caller of `waitFarmStatus` now gets the last status on a timeout.
- **F9:** The doc text is accurate for `os.OpenFile` with `O_TRUNC`, as the review states.

Calls made:
1. `cat internal/gatecli/heavytree_test.go` plus a grep for the `holdHeavyTree` call sites: my context did not hold the bound's hold and nesting semantics, or the unit constants.
