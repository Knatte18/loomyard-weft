```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: run each function and branch the diff adds or changes with concrete inputs, and report wrong results, swallowed errors and inconsistent failure states.

**Cases run**
- `inspectPair`, standing on a colleague's branch `knut/x` (prefix `hanf/`, slug `s`): `OwnBranch` = `hanf/s`, and both own flags are read. Correct.
- `inspectPair`, detached HEAD: `PairBranchVerdict` falls back to the records worktree's code branch, then the local name. It names the colleague's branch or the own one, and either path is right. Correct.
- `inspectPair`, no local own branch: `OwnBranch` = `names[0]` and both flags are false. No local delete is made, and the `Then` job still deletes origin's copies, archiving origin's records tip through `localOrFetchedBranchTip`. Correct.
- `inspectPair`, a colleague's branch whose last segment equals the slug (`knut/s`): `slugOfBranch` gives `s`, so there is no own path. `DeleteTaskOnOrigin` is true, so origin's `knut/s` is deleted whenever its tip is landed. Incorrect against "never deletes a code branch the pair did not make". This predates the diff, but the diff's new check is where it stays open.
- `readRecordsTip`, local mode with `SiblingBranch=false` and `OwnSiblingBranch=true`: reads the own tip and returns before the missing-branch error. Correct.
- `readRecordsTip`, outside local mode with no records origin: returns before `readOwnRecordsTip`, so `OwnRecordsTip` is "" and no own tag is made. This matches the main archive. Correct.
- `readOwnRecordsTip`, read failure: wrapped in `ErrArchiveFailed` outside local mode and returned as is in local mode. Correct.
- `removalOwnBranchActions`, own tip equal to `taggedTip()`: no second tag. Own tip "": no tag. `HeldTip` set: compares against the held ceiling. Correct.
- Executor, a failure inside an action list: the list stops at the first failed action (`executor.go:156-158`).
- `Removal`, the own tag fails: `isOwnBranchAction` is true and `!done` on a tag gives `Answer{}`, so the removal ends and `RemovalFailure` reports the tag. Correct in itself (see finding 2).
- `Removal`, the own records `ref_delete` fails or is refused: the list stops before the own code delete, and `Removal` goes on to `removalHandOver`. `RemovalFailure` returns false because the last action is a `ref_delete`. `RemovalResult` sets no reason for a records-store own delete. Incorrect: see finding 1.
- `Removal`, the own code delete is refused by the gate: `OwnBranchKeptReason` is set and the hand-over follows. Correct.
- `RemovalJob`, colleague case: the main job deletes the colleague's records branch on origin but not the colleague's code branch. `Then` carries the own branches, and `DeleteWeftOnOrigin` follows `ownSiblingBranchLeft`. Correct.
- `RemovalResult`: the own records and code deletes map to their steps. The own archive tag is skipped by `continue`, so no field names it. Minor (finding 3).
- `runRemoteTeardown`: `Then` runs only when `out.err == nil`. A delete that reached origin and was kept sets no `err`, so `Then` still runs. Correct.
- `remoteOutcome.failure`: returns the main error first, else `Then`'s, recursively. Correct.
- `teardownFailures`: recurses into `Then` only when `out.then` is set. Correct.
- `noticeRemoteTeardown` and `RunTeardownChild`: the pending record is kept or cleared on the joined failures. Correct.
- `finishTeardownHold`: a handed-off child has `then` nil, so `RemoteThen` is zero and no origin steps are claimed. Correct.
- `removePair`: a `Then` failure now returns `RemoteErr` after the steps are appended. Correct.
- `dropPairRecords`: the loop walks the `Then` chain. Correct.
- `readParentAhead`, another run's landing on the first-parent line beyond the upstream: it is found, the function returns early, and `handOverParent` leaves the parent alone. Landings are no-ff or squash commits (`landingshed/finalize.go:720`), so they sit on the first-parent line. Correct.
- `readParentAhead`, `firstParentLog` fails: the error is returned and the read fails, with no reset. Correct.
- `OtherRunLandings`, the run's own trailer and commits with no trailer: both left out. Correct.
- `RepoHandles.repo`, concurrent use: the map is guarded by a mutex, and gitrepo's go-git access sits behind `goGitMu`. Only reads go through these handles. Correct.

**Findings**

1. MEDIUM, design. `internal/fabriccore/removal.go:343-349` (`Removal`), also `RemovalFailure` and `RemovalResult`.
   A failed or refused delete of the slug's own local records branch is swallowed.
   The executor stops the list there, so the own code branch delete never runs.
   `Removal` then hands over as if the removal had finished, and `RemovalFailure` reports nothing because the last action is a `ref_delete`.
   `RemovalResult` sets `OwnBranchKeptReason` only for the code store, so the result reports no failure and no reason for either own branch.
   `Then.DeleteTaskOnOrigin` stays true, so origin's own code branch may be deleted while the local one was never attempted.
   Evidence: `executor.go:156-158`, `removal.go:343-349`, `removal.go:493-503`, and `RemovalFailure` at `removal.go:~413`.

2. LOW, design. `internal/fabriccore/removal.go:345-346`.
   When the own records tip's tag fails, the removal ends before the hand-over.
   The colleague's worktrees and local branches are already gone at that point, and the colleague's records branch on origin was never handed for deletion.
   A re-run's `inspectPair` then finds only the slug's own branches, since `PairTaskBranch` falls back to the own names.
   That re-run never reaches the colleague's records branch on origin, and it is left behind for good.
   Evidence: `removal.go:343-349`, `fabriccore/pairbranch.go:142-168`, `remove.go` `inspectPair`.

3. NIT, design. `internal/fabriccore/removal.go:493-503`.
   The own records archive tag is skipped by `continue` in `RemovalResult`.
   No field of the result names the tag that holds the own records tip, unlike `ArchiveTag` and `SetAsideTag` for the main tip.

4. LOW, design. `internal/fabricengine/remove.go` `inspectPair`, at `if slugOfBranch(t.cfg, warpBranch) == slug`.
   A checked-out colleague's branch whose last segment equals the slug, such as `knut/<slug>`, reads as the pair's own.
   The job then sets `DeleteTaskOnOrigin`, so origin's colleague branch is deleted when its tip is landed.
   The slug's real own branches are also left behind.
   Evidence: `fabriccore/pairbranch.go:25-30` (`SlugOfBranch` trims through the last `/`).

**Tool calls**
- `remoteteardown.go` `readRecordsTips`, the `RunTeardownChild` tail and the `RemovalResult` loop: how the `Then` job's records tip is read, and how failures settle the pending record. The manifest held only the field registration.
- `executor.go` `runRule`, grep: to find whether an action list stops on a failure.
- `executor.go:106-170`: the action loop's stop-on-failure.

No throwaway repositories were created.
