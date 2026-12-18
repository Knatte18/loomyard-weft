```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1–F5) that the fixer carried out as proposed.

**Findings**

1. **LOW**: the F2 change (`contracts/specs/raddle-proposal-spec.md`, "Raddle-File checks only its form and its hub, since a done entry may have been pruned…", and the matching line in `raddleBoardContext`'s comment) omits what happens to the wait afterwards.
   - Case: the foreign entry is done and pruned before filing, and this board has never recorded it as done. Filing now succeeds, but `seedForeignWaits` gets `ForeignGone` from `Refreshed` (`foreign.go:124-125`).
   - The filed part's wait then stands until `lym board set-deps` drops it (`dobbyengine/foreignwaits.go`, `ForeignGone` notice; `boardengine/doc.go:39`).
   - So the reviewer's premise that "the wait is met" is not something the board can see. Proceeding is still right, but the spec should say the wait is kept, marked gone, until it is dropped.

2. **LOW**: the F5 change (`foreignhub.go`, `"lym creel hubs does not list hub %s: %w"`) wraps every `hubPathOf` error.
   - `hubPathOf` also fails when `standalonestate.UserStateDir()` or `hubregistry.Open` fails.
   - In those cases a listed hub is reported as unlisted, which is the same kind of misreport F5 set out to remove.

F1, F3 and F4: I built no case where the proposal is wrong.

Outside my lens: `internal/raddleparser/doc.go:22` still says a foreign `depends_on` is judged "against that hub's board", which no longer holds for a filing run.

Tool calls: none.
