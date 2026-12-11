```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I checked whether each planned test row reaches the branch it claims, would fail if the code were wrong, and is needed.

Findings:

1. MEDIUM — Card 7 `TestSquashBoardDaily`, row `AChangedOutcomeRecordsOneEventAndARepeatRecordsNone` (D8, "the day's first attempt always writes a line"). The row never reaches the `OutcomeDay` branch. Its sequence is lease refused, lease refused, squashed on day 1, then nothing to fold on day 2. Day 2's outcome differs from day 1's last outcome anyway, so a `finishBoltSquash` that compares only `Outcome` and ignores `OutcomeDay` still records three drafts and passes. Fix: make day 2's first outcome repeat day 1's last. One way is a lease refusal at the end of day 1, then a lease refusal at day 2's first tick, which must still record a draft.

2. LOW — Card 2 `TestPlanBoltSquash`, row `AFutureDatedCommitCountsAsTodayAndHoldsNothingBack`. This row cannot fail if `PlanBoltSquash` drops the cap at today. A future-dated commit's day is ≥ today ≥ the cutoff with or without the cap, so it is kept either way, and the old commits before it fold either way. The cap itself is pinned by `internal/fabriccore_test#TestEffectiveDays` row `AFutureDateIsCappedAtToday` (`internal/fabriccore/boltsquashday_test.go`). The criterion asks for this row, so keep it, but the Intent should not claim it pins the cap; it pins only that the future commit stays in `Rest`.

3. LOW — Card 2 `TestCheckSquashedChain`, row `AKeptCommitWhoseCommitterDiffersFails`, is ambiguous. In the card's own terms, "kept" can mean the folded prefix (`Kept`). The check compares that prefix by SHA only, so changing a prefix commit's committer with its SHA unchanged passes the check, and the row's "fails" would be wrong. The card should say the row changes a `Rest` commit, the one the field comparison covers.

4. LOW — Card 3 `TestHistoryRewrites`, row `ImportChainReusesEachTreeAndIdentityAndLeavesNoRef`. The fixture can't catch a wrong tree or a swapped identity:
   - `commitAllAt` makes `--allow-empty` commits (`internal/gitrepo/blobread_integration_test.go:25`), so all three commits share one tree. An `ImportChain` that writes the wrong commit's tree, or the first tree for every commit, passes "same trees".
   - `commitAllAt` gives author and committer the same date, and the same identity from the test environment. So a stream that swaps the `author` and `committer` lines, or writes one date for both, also passes.
   - Fix: give each commit its own file content, as `writeFile` plus `commitAll` do, and give the committer a name, email and date distinct from the author's.
   - Card 1's extension of `TestFirstParentReads` has the same gap: when the committer equals the author, a read that copies `%an` into `CommitterName` passes.

5. LOW — Card 5 `TestBoltSquash_FoldsOriginAndRealignsBothClones`, row Days. It compares "every commit from day base+6 on" with "the chain read before the squashes", but the Lease row adds the second clone's commit X after the base+13 commits. If the implementer reads that chain before the Lease row, X is an extra commit at the tip: the order check breaks, or X goes unchecked. The card should say the reference chain is read after the Lease row, so X is included; X stays in `Rest` in both squashes. The Expiry row's "chain read before the first squash" needs the same wording.

6. LOW — Card 7 `BoltSquashDeps`: a nil `Enabled` with a non-nil `Squash` has no stated meaning. The card states a nil `Squash` (no job) and a nil `Owner` (not owned elsewhere), but not a nil `Enabled`. Under D4's bound ("With the switch off, no code path rewrites the board branch"), a nil `Enabled` should read as off. Without that stated, a hand-built receiver could reach the verb.

7. LOW — Card 8 adds no test for `Enabled` reading `fabric.bolt_squash`. This read is the only guard on the force-push. A tag mismatch fails safe (the field stays false), but a wiring that answers true for another key would let the job run with the switch off, and no test covers that. A row in an existing `fabricengine` config test, if one loads the template, would close the gap. Not BLOCKING: the dobby seam test pins the gating.

Rows and new tests not listed above reach their branch and would fail if the code were wrong:
- card 4's extended reconcile subtest: `realignBolt` is the shared mover, and `replay.go` writes no backup ref that would keep `tip` reachable;
- card 5's Lease, Baseline, first-clone-level and Replay rows;
- card 7's gating table, its row on a pushed squash or nothing to fold ending the day, and its hourly lease-retry row.

`Deps.PauseCovers("")` covers only a hub-scoped entry, as card 7 claims (`internal/pauserecord/record.go:154`). No new top-level test duplicates an existing one.

Calls made:
- grep of `internal/fabricengine/replay.go` for backup or update-ref writes, plus a read of `commitAllAt` in `internal/gitrepo/blobread_integration_test.go`. My context lacked both: whether the replay leaves a ref reaching old commits, and how card 3's fixture builds its commits.
- read of `Entry.covers` and `Record.Covering` in `internal/pauserecord/record.go`. My context lacked what a coverage read with an empty slug covers.
