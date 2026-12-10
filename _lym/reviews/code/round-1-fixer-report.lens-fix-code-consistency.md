```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix set for F2–F7 agrees with the code and docs around it, and rerun the searches behind F2 and F7 so the fix covers every member of each set.

Findings whose set I left unchecked: none.

**[LOW] The change description overstates where `SettleOwedPush` runs**
- Changed text: `_lym/landing/summary.md`, under "The change": "`boardengine.SettleOwedPush` runs after every push of the board's checkout but the clone's seed push".
- `Board.PusherSync` (`internal/boardengine/sync.go`) pushes the board's checkout through `syncBoard` and never calls `SettleOwedPush`. The board pusher clears its own ledger entry through `internal/runpusher`.
- So the sentence names one exception when there are two. Either name the board pusher's own push as handled by its own ledger, or say the call follows every push made outside the board's pusher.

**F2's set (every push of the Bolt branch): covered.**
- The production pushes outside `fabricengine` are `configcli/hubwide.go:177` and `:260`, `fabriccli/shortname.go:56`, `fabriccli/fabric.go:727`, `boardengine/ownerset.go:259` and `boardengine/sync.go:115`. Each one except the `PusherSync` path is followed by `SettleOwedPush`.
- Inside `fabricengine` the only push is the clone seed (`clone.go:880`), which the review exempts.
- The remaining `NewBolt` users either commit only (`hubevents/record.go:270`, then they start the pusher) or are fixture code (`hubforge/hub.go:388`).
- `battencli/catchup.go`'s `seams.Push` pushes pairs, not the Bolt.

**F7's set (lists of owed-push causes): covered.**
- `pattern/PATTERN-pair-remote.md:59` covers rescue alarms, not owed pushes in general, so it needs no change.
- The `docs/research` hits are dated research records.

**Rename twins: none stale.**
- No reference to the old two-argument `settleOwedPush` is left.
- The `boardengine/doc.go` line, the test file header and the summary's Tests line all match the merged step.

No throwaway repository was created.

Tool calls:
1. Grepped the Bolt push sites, the `settleOwedPush`/`SettleOwedPush` references and the owed-cause lists, to rerun the F2 and F7 searches; my context held only the files the fixer read.
2. Grepped the push calls inside `fabricengine` and the packages that call `NewBolt`, to find Bolt pushes outside the sites the review named.
3. Read the `bolt.go` method around line 131 and the `NewBolt` call sites in the other packages, to see whether any wraps a push.
4. Grepped those packages for `Push`/`PushRecorded`/`Sync` calls, because the earlier window was too narrow to rule them out.
