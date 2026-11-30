```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch with concrete inputs.

## Cases run

**`internal/loomshed/dependencyawait.go` `Call`**
- No record → Done. Correct.
- Settled, after-plan → clears `ahead_of`, Done. Correct.
- Settled, before-plan → Done. Correct.
- Before-plan with verdict `ahead` → Done. Correct.
- Wait with one pending dependency → `park`. Correct.
- Nothing pending, record parked → clear committed alone, then merge, merged-tip mark, AlignTip, SetAheadOf(nil), settle. Correct.
- Merge gives a reason → Stuck, park clear already committed, no merge marks. Correct.
- Merge errors → error wrapped. Correct.
- Crash after `MergeParent` wrote the merge record, before the merged-tip mark: re-entry reads Pending again.
  - If a dependency is pending again, it parks again on a HEAD that is already merged.
  - Once none is pending, `MergeParent` reruns as an up-to-date or fast-forward merge, and the earlier aligned tip is kept.
  - Correct.
- Crash after the merged-tip mark, before the settle: re-entry skips Pending and the merge; AlignTip and the `ahead_of` clear are idempotent. Correct.
- `MergedTip` is set but the merge record is absent (the scratch-dir record is gone, for example after a handover): AlignTip errors on every pass, with no way forward. Finding 4.

**`park` / `unpark` / `mark`**
- Committed mark held by another row → re-marked and committed. Correct.
- `CommittedRecord` read fails → error. Correct.
- Clear only the committed record holds → committed. Correct.
- Neither record holds a mark → no commit. Correct.

**`internal/landingshed/parentmerge.go` `MergeParent`**
- `CommitStatus` nil → skipped. Correct.
- Paused lock wait → reason returned, so DependencyAwait is Stuck. Correct.
- HEAD not an ancestor → `headAheadReason`. Correct.
- Ancestor → pre-merge clear, resolve with fast-forward, record keeps the earlier aligned tip, `MergeCommit` is the tip. Correct.
- Tracked dirty task tree: Parent-Align's `gate.clean` before the merge is not run, so a dirty tree reaches `Resolve`. A refusing merge then surfaces as a hard error with no way forward. Finding 5.

**`headAheadReason` / `owedLandingWayForward`**
- Own commit → "own" kind. Correct.
- Hand commit on the local parent → "other" kind. Correct.
- Parent ahead by owed landings alone, with a failed-push record → every parent-held commit is "owed". Correct.
- Owed landing with no failed record → "other", which matches D5's wording. Correct.
- `ParentAheadByOwed` or `OwedPushWayForward` nil → "". Correct.

**`internal/loomcli/landingdeps.go` `parentFailedPushWayForward(owed)`**
- `owed=false` keeps the old `!IsPushOwed` behaviour. Correct.
- `owed=true` takes the first owed record of the code branch or the records branch. Records push before code, so the records record's way forward fits. Correct.

**`SetAlignedTip`**
- Absent record → error. Correct.
- Same tip → no write. Correct.
- New tip → other fields kept. Correct.

**`internal/landingshed/parentmerge.go` `BranchPoint`**
- No record → merge base. Correct.
- Record with a merged tip → that tip. Correct.
- Record with an empty tip → merge base. Correct.
- Undecodable record → error. The sibling readers fall back instead. Finding 2.

**Callers of `BranchPoint`**
- `pairMergeBase`, `gitFacts`: delegate to it. Correct, apart from finding 2.
- `parentMergeBase` used by `taskMergeBase`: unchanged behaviour. Correct.
- Drift-Await uses the branch point only to word its ways forward (`internal/driftengine/await.go:83`). The capture is judged against HEAD, so moving to the merged tip does not change pass or fail. Correct.

**`internal/loomcli/aheadwiring.go` `aheadCheckGotoGuard` / `codeBranchHoldsOwnCommit`**
- Target is not Ahead-Check → admitted with no read. Correct.
- No own commit → admitted. Correct.
- Own commit → refusal naming the way forward. Correct.
- Fast-forwarded HEAD equal to the merged tip → admitted. Correct.
- Unreadable branch point or no parent record → an error refuses the move. Acceptable.

**`internal/loomcli/aheadwiring.go` `pendingDependencies`**
- Entry absent → nil, so the row merges. Acceptable.

**`internal/loomshed/aheadcheck.go` `awaitApproval` / `notApproved`**
- First yield → FirstYield and LastYield set, Yield. Correct.
- Within the wait → LastYield rewritten, Yield. Correct.
- Past the wait → verdict `wait`, with no LastYield write. Correct.
- `SnapshotWait` error → returned. Correct.

**`internal/battenshed/innerrun.go` `progressTime` and the respawn reset**
- Seam nil → zero time. Correct.
- Seam error → hard error. Acceptable.
- Child's record write lands after Run-Shed's post-spawn sample → the count resets. Correct.
- Child's record write lands before the post-spawn sample → absorbed into `respawnStatusTime`, so the count is never reset. Finding 1.

**`internal/battencli/wire.go` `ChildProgress`**
- Worktree absent → zero time. Correct.
- Record absent → zero time. Correct.
- Stat error → error. Correct.

## Findings

1. **MEDIUM, design** — `internal/battenshed/innerrun.go:514-521`. The respawn reset depends on the child writing its progress record after Run-Shed's post-spawn sample.
   - `Spawn` returns once the child's `lym loom start --no-wait` bootstrap exits (`internal/battencli/wire.go:1584`).
   - Run-Shed then sets `respawnStatusTime = progressTime(...)`, read right after the spawn (`innerrun.go:514-521`).
   - Nothing orders Ahead-Check's yield write after that read. A child pass that rewrites the record before the read is absorbed into `respawnStatusTime`, so the next Call sees no newer write and counts toward `respawnCap`.
   - A run that keeps losing that race stops being re-called before `snapshot_wait_min`, which breaks the round-3 requirement.
   - The new test only drives the favourable ordering: it runs `check.Call` after `h.pass()` returned and then sets the mtime forward (`internal/battenshed/innerrun_respawncap_test.go:243-249`).
   - Fix: read the progress record's time before `Spawn`, keeping the status-file baseline after it. Add a test row where the child writes during the spawn.

2. **MEDIUM, design** — `internal/landingshed/parentmerge.go:221-229` (`BranchPoint`). An undecodable merge record is now a hard error in `pairMergeBase` and `gitFacts`.
   - That blocks the Drift-Baseline and Drift-Await branch-point reads, the drift verbs' `gitFacts`, and the Ahead-Check goto guard.
   - Before this diff, none of those readers read the merge record.
   - Its siblings read a damaged record as absent: `readMergeBefore` (`internal/landingshed/parentalign.go:46-47`, "so a damaged record cannot block every later merge") and `taskMergeBase` (`internal/loomcli/subjects.go:131-134`).
   - Fix: log at Warn and fall back to `mergeBase()`, as those readers do.

3. **LOW, design** — the Ahead-Check goto guard (`internal/loomcli/aheadwiring.go`, `codeBranchHoldsOwnCommit` / `aheadCheckGotoGuard`).
   - If finding 2 is left as it is, a damaged merge record also refuses every goto to Ahead-Check with an error that names no way forward.
   - This is the same defect as finding 2, seen at a second site, and fixing finding 2 fixes it.

4. **LOW, design** — `internal/loomshed/dependencyawait.go:230-232` with `internal/landingshed/parentmerge.go:202-209`.
   - Once the merged-tip mark is committed in the tracked plan-ahead record, a missing merge record makes `SetAlignedTip` fail ("no merge record").
   - The merge record lives in the untracked loom scratch dir, so a handover between the merged-tip mark and the settle is one way to lose it.
   - Every resume then errors in the same place, and the error names no way forward.

5. **LOW, design** — `internal/landingshed/parentmerge.go:88-101`. `MergeParent` skips Parent-Align's clean-tree check before the merge (`parentalign.go:171`).
   - A tracked dirty task tree reaches `Resolve`.
   - Depending on what is dirty, the merge either carries the dirt forward or fails as a hard error, "merge-in against parent branch", with no way forward. Parent-Align gives a Stuck that names the dirty paths instead.

## Tool calls
1. grep for `branchPoint`/`BranchPoint` in `driftwiring.go` and `driftengine`: to learn what the changed branch point feeds, which the manifest did not cover.
2. `internal/driftengine/await.go:60-130` and the `parentTipsReader` fetch: to see how Drift-Await uses the branch point.
3. grep of batten's spawn path in `internal/battencli`: to find out how Run-Shed's Spawn runs the child.
4. `internal/battencli/wire.go:500-529`: `childStartArgs` (`--no-wait`).
5. `internal/battencli/wire.go:1560-1604`: the Spawn closure (`cmd.Run`), to order the child's write against Run-Shed's post-spawn sample.
