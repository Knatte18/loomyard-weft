```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, mapping the diff's changes to the record's decisions and added entries.

**Per change → decision**

| Change | Traces to |
|---|---|
| `fabriccore/teardownjob.go`, engine type and wording switch (including the one-line type rename in `taskbranchdiscard.go`) | Goal, D2 (card 1) |
| `fabriccore/teardownchild.go`, `runRemoteTeardown`/`teardownRun`, `pushOwedTagsByRule`, archive helper deletions, child read hook | D2, D3, D4; added "Card 02" (card 2) |
| `fabriccore/removal.go`, `remove.go` rewrite | D2–D5; added "Card 03" (card 3) |
| `fabriccore/cleanup.go`, engine `cleanup.go` | D2–D4 (card 4) |
| `fabriccore/remotewarp.go`, engine `cleanupremotewarp.go` | D2–D4 (card 5) |
| `fabriccore/prune.go`, engine `prune.go` | D2–D4 (card 6) |
| `fabriccore/ownerarchive.go`, engine `ownerarchive.go` | Goal (card 7) |
| Two parent-merge rows moved from `handover_integration_test.go` to `pairteardown` | D12, goal "D12 move" (card 7) |
| `9c409e1de`, per-call notifier in the moved rows | forced by the move and the parent merge |
| `fabriccore/remoteleftover.go`, engine probes | Goal (card 8) |
| `fabriccore/teardownlock.go`, `DetachedPush`, lock refusal | Goal (card 9) |
| `export_test.go` snapshot hooks, seam tests, `Mutations` assertions (including `fabriccli`) | D6, D5 |
| `Snapshot` fields, `fabriccore/doc.go`, engine `doc.go`, file comments, `livestate_*` comments | forced |
| `unlandedReason` `what` string renamed | forced (merged helper); no output effect, since only `Reason` is read |
| Test deletions and shrinks | added "cuts fabric's test code", D5, D6 |

No change is untraceable.

**Per decision → changes**

| Decision | Built by |
|---|---|
| D2 | cards 1–6 |
| D3 | cards 2–6 |
| D4 | cards 2–6. The recorder clause is already in `pattern/PATTERN-fabric-boundary.md` at line 115, so nothing is owed. |
| D5 | every card |
| D6 | seam tests and core rows |
| D7 | type moved to core with no alias |
| D9 | only this concern's engine files changed |
| D11 | naming in the new code |
| D12 | the `pairteardown` move |
| D13 | concern production files hold no cut import, so none is owed |
| Goal: test outside fabric removing a hubforge pair | already held by `internal/pairteardown/leftover_integration_test.go:120` `TestRemoveOrphanPair` |
| Goal: child entry point takes installed seams | no change needed (no required seam) |
| Goal: rules of pendingteardown in core | only partly (finding 3) |
| Added: push-retry-not-halt dependency; hubforge/boardkit/envkit; secret path; process seams | nothing owed in this part |
| Added: cuts fabric's test code | only partly (findings 1 and 2) |
| Added: Card 02; Card 03 | built |

**Findings**

1. **BLOCKING, scope.** Location: `internal/fabriccore` and `internal/fabricengine` `*_test.go`.
   - The part's test code grows instead of shrinking. Over the range, test files are +2476/−1991: `fabriccore` +1573, `fabricengine` +851/−1990, others +52/−1. Fabric's own test code is therefore a net gain of about 430 lines.
   - This misses the added entry "The restructure cuts fabric's test code" and the acceptance criterion "each part's fabric test code shrinks". The entry says review raises a part whose test code "grows or barely shrinks".
   - Evidence: `git diff --numstat 19878881..HEAD -- '*_test.go'`; `_lym/discussion/decision-record.md`, that added entry and Acceptance criteria.

2. **MEDIUM, scope.** Location: commit messages of the range, and the kept tests in `internal/fabricengine`.
   - Many tests of this concern that were kept have no stated "rule it alone guards" in any commit of the range, and there is no `_lym/landing/summary.md`. Examples:
     - `remove_archive_integration_test.go`: all of `TestRemove_ArchivesWeftTipBeforeTeardown`, `_ReusesSameTipArchiveTag`, `_LeavesAnOwnerArchiveTagOutOfTheTeardownArchive`, `_UnreachableOriginFailsClosed`, `_NoOriginSkipsArchiveAndCompletes`.
     - `remove_finish_integration_test.go`: its four tests.
     - `remoteteardown_test.go`: the child lock, busy, input, args and notice tests.
     - `remoteteardown_rerun_integration_test.go`: its three tests.
     - The tests in `remoteteardown_childhold_`, `remove_guard_`, `remove_junctions_` and `remove_leftoverdir_integration_test.go`.
     - `TestCleanup_PrefixSetOverBareSlugOrphan` and `TestCleanup_NeverPushedOrphanIsIdempotentOnRemote`.
     - `TestRemove_TeardownLockAgainstThePairsPush`.
   - The added entry requires the rule for each kept or moved test.
   - Some also look like they guard no rule of their own. `TestRemove_NoOriginSkipsArchiveAndCompletes` repeats `TestRemoval/NoOriginSkipsTheArchiveWithItsReason`. `TestRemove_ArchivesWeftTipBeforeTeardown` overlaps `TestRemove_Snapshot`.
   - Evidence: the added entry; a grep of every `Test` name in the concern's test files against `git log --format=%B` over the range.

3. **MEDIUM, scope.** Location: `internal/fabricengine/pendingteardown.go`, `SettleGonePairTeardown` and `PendingTeardowns`.
   - The goal moves the rules of `pendingteardown` into `internal/fabriccore`, but these stay in the engine:
     - The settle's rule: act only when a record exists and nothing of the pair remains; push the owed tags before clearing the record; report the `pending_teardown` step and the stray path.
     - The listing rule: a record whose lock is held is not listed.
   - Only `PendingTeardownOf` and `PendingWayForward` moved. No tier0 row covers the settle's refusals, verdicts or action order, although the acceptance criterion asks that of each moved verb.
   - Card 1 and card 2 only retype the settle and swap its push call, so the omission starts in the plan. The goal and the criterion are not met by the diff either way.
   - Evidence: `internal/fabricengine/pendingteardown.go:75-108`; no settle rule in `internal/fabriccore/teardownjob.go`.

**Tool calls**
1. Test numstat totals, cut imports in the concern's production and test files, and `TestRemoveOrphanPair`: none of these were in the manifest.
2. `checkUnlandedRemoteTip` and `destructiveRefusal.Error` in `destroy.go`: needed to see whether the renamed `what` string reaches output.
3. Test names in the concern's test files against commit messages, and the `SettleGonePairTeardown` test callers: those test files were not in the manifest.
