```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as written. I read the code and ran no tests.

**1. LOW (F1): the committed record can hold `Realigned` with no entries recorded**
- **Changed text:** `internal/loomshed/dependencyawait.go#keptRealignedMark`, and its doc "once the committed record holds it too".
- **Problem:** the proposal assumes only the decision verb's commit puts the working realigned mark at HEAD. That is not so.
- **Evidence:** `statusCommitPathspec` (`internal/loomcli/wiring.go:113-120`) stages the whole of `LoomDurableDirRel()`, which holds `plan-ahead.json`. Any status commit after `writeRealignedMark(true, titles)` and before the verb's commit therefore commits the mark alone. That includes a concurrent one, or one made after a crash.
- **Effect:** after a crash, the re-entry then skips step 6 and the proposals are lost, which is F1's own defect.
- **Bound:** a plain crash and resume of a run still `running` makes no resume write (`internal/shedengine/run.go:319`). The window is a status transition from somewhere else.
- **Possible check that holds:** whether the committed decision or amendment record carries `RealignedTitles`. I have not tried it.

**2. LOW (F1): re-running the fixer after a crash inside the verb can record the entries twice**
- **Changed text:** same function, "A mark the committed record lacks … is cleared and step 6 runs".
- **Problem:** a crash after `decisionVerb` has appended to the decision and amendment records, but before its commit, leaves both files dirty. The proposal clears only the plan-ahead mark.
- **Effect:** the re-run appends the same `(ahead-align, …)` headings and amendment titles again. `AppendDecisions` checks only sections, so nothing refuses a duplicate. `checkDarnRecord` refuses the dirty record only on a recipe with a record-writing row.
- **If the re-run proposes nothing:** `route` still sees the uncommitted amendment record and reroutes.

**3. LOW (F2): a crash before the status write still loses the over-cap Stuck**
- **Changed text:** `showOverCap`.
- **Problem:** the proposal clears the key in its own commit before the Stuck is returned. A crash between that commit and the engine's blocked-status write leaves `Merged` set and `RealignOverCap` empty.
- **Effect:** the re-entry routes, and on a clean gate is Done without naming the report. F2's summary listed "a crash" among the losses.
- **Fixer-report:** this residual window should be stated there rather than reported as closed.

I found nothing wrong in the F3, F5, F6, F9, F10, F11, F12, F13 or F14 proposals.

Outside the proposal (F8), one note: a crash between `MergeParent`'s record write and the merged-tip mark makes the re-merge record an up-to-date merge with `TaskBase` equal to the merged tip. The range is then still empty, and the new check does not catch it.

Tool calls, five of six:
- grep for `commitRunStatus` and the plan-ahead and durable-dir path users: my context did not show which commits stage the record.
- `wiring.go:100-150` and a grep for durable pathspec helpers: `statusCommitPathspec`'s contents were not in context.
- grep for the `CommitStatus` callers: when the status commit runs was not in context.
- `wiring.go:190-225` and `shedengine/run.go:975-998`, plus a grep for the state writes: what the status commit stages and when `persist` calls it.
- `run.go:290-325` and the commit-status seam: whether a resume after a crash writes status before it calls the producer.
