```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-shaped finding.

**Findings left unchecked:** F1 (its premise is a line-count measure, so there is no member search to rerun), and F2 and F6 (single sites).

**Findings**

1. **MEDIUM** — F4, rows added in `internal/fabriccore/reconcile_test.go` (`TestReconcileSweepFlow` verdicts). Several failure and detail branches of `walkReconcilePair` and its helpers still have no verdict row:
   - `"read the anchor: "` (`MarkerLayoutError`)
   - a non-empty `MarkerError`
   - `"read warp branch: "` (`BranchError` appears only in the flow row `UnreadableBranch`, which checks the next step)
   - a non-empty `MoveError` (`MoveStanding` covers only the way-forward arm)
   - the `"weft lock directory restored at "` detail
   - a successful wire appending `RepointedDetail` (`broken` appears only with a failed or unread wire)
   - a non-empty `ScratchDetail`

   Evidence: `internal/fabriccore/reconcile.go`, in `walkReconcilePair`, `repairReconcilePair`, `settleReconcileMarker` and `repairReconcileJunctions`, set against the verdict table. The review's summary is that the tables "miss many verdict and failure branches". Its list of names was not the whole set.

2. **LOW** — F4, rows added in `internal/fabriccore/pull_test.go`. `pullRecordsVerdict` loops over six errors. `SidesErr` had a row and four of the other five now do, but `NamespaceErr` still has none: `NamespaceUnread` is a flow row only. The `ProbeErr` early return also has no verdict row.

3. **MEDIUM** — F3, `internal/fabricengine/executor.go`, the new `errors.As(err, &refusal)` arm in `outcomeClassOf`. `TestOutcomeClassOf` (`internal/fabricengine/executor_test.go:329-348`) has one row per class and none for `OutcomeRefused`, so the new mapping is missing from its own table. It is held only indirectly, by the shed test `TestReplayRefusesAnUnsuppliedCodec`. A row such as `{"Refusal", &fabriccore.Refusal{Reason: "unsupplied"}, fabriccore.OutcomeRefused}` closes it.

4. **LOW** — F8, `internal/fabricengine/boltreplay_test.go`, the `readers` map. The Bolt pull's new readers were added, but the same kind of new reader in `pull.go` is still absent. `pullSteps.read` calls `readEndedStep` (`pull.go:386`), and `pullSteps.readWeftEnded` (`pull.go:502`) reads the ended-set candidates. The `pull.go` entry lists only `Fabric.weftEndedByOrigin` and `Fabric.weftEndedCandidates`. Whether the scan stays clean over those two methods is unverified.

**Checked with nothing to report**
- F5: the only `pattern/` or `doc.go` mention of a moved test is the corrected one. The other hits are dated benchmark and research documents.
- F10: no second copy of the first-outcome-of-a-kind lookup turned up among the outcome-loop hits. I matched those by search line only.
- F9: no test comment still names `applyStaleRemoval`.

**Extra tool calls**
1. Grep for ended-set reader definitions and callers in `internal/fabricengine`: my context did not hold all the callers.
2. Grep for moved or deleted test names in `pattern`, `docs` and `doc.go`: not in context.
3. Grep for outcome loops in `internal/fabriccore` and for `applyStaleRemoval`: not all those files were in context.
4. Grep for `outcomeClassOf` and `OutcomeFailed` in engine tests and kits: not in context.
5. Read of `executor_test.go:290-359`: the mapping table was not in context.
