```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: re-ran each set-premise finding's search against the committed change set.

No findings.

Checked:
- **F4, rerun sites:** `rerunAfterFarm` has one caller, `runFarm` (`farmroute.go:343`), and `notePlacement` now precedes it at `:342`. The other local fallback, `end.fallback` in `placeRun`, already records local with its cause.
- **F1/F5, `placed` callers:** both are in `placeTier` (`farmchoice.go:118`, `:137`). The `:137` path keeps `last`, which stays the last weighing with both machines, and `placed` adds the cause only for a local grant whose choice picked the farm. I traced the farm-down sequence and it holds.
- **F2/F6, `ChoiceRecord{` constructors:** only `farmchoice.go:196` and `:199` (both in `weighMachines`), plus `Placement.Record`. The unread-pool site sets `LocalUnread`. No other constructor of `ChoiceRecord` or `QueueEntry` exists.
- **F8, wall-clock reads:** the weighing's only `time.Now()` was `Now:` in `weighMachines`, now `choiceNow()`. The remaining `time.Now()` calls in `farmchoice.go` (`:164`, `:167`, `:263`, `:273`) are redial and wait stamps, outside the finding.
- **F3, record writer:** `run.go:821` is the single writer of `record.Placement`. The test table covers each farm-route path that reaches it.
- **JSON readers/goldens:** the only other files naming `QueueEntry` are unrelated `QueueEntry` uses in the landingshed and loomcli tests.

Unchecked: F7, F9 and F10 have no set premise.

Tool calls:
1. `grep` for `rerunAfterFarm(`, `ChoiceRecord{`, `.placed(`, `notePlacement(`, `startWait(`, `localPickLine(` and `time.Now()` in the gatecli non-test files, plus `e.placement` and `.Placement` writers. My context held the edits but not the callers.
2. `grep -rln` for `local_waiters`, `"choice"`, `farm_queue`, `ChoiceRecord` and `QueueEntry` repo-wide, to find other readers or goldens of the record's JSON.
3. `grep -n` of the two other files from call 2, to see whether they use the same type.

No throwaway repositories created.
