```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input and checked the result.

**Cases run**
- `fabriccore.UnaccountedMoveChanges`: tried a clean rename set, D/A pairs, an edit, an untracked file, the marker, and empty input. Correct on the move's staged states. Wrong on the move's own unstaged states (F1). It also accepts a staged addition made after the kill (F4).
- `refuseUnaccountedMoveChanges`: status error is wrapped; `:(literal)` pathspecs are correct; `.lym` is left out. Correct. Calling it before the restore produces F1.
- `AnchorChange.resume`: the landed case returns early; the unlanded case runs the refusal, then `recoverUnlanded`. Dropping the after-restore `refuseUnsettledMoveSource` loses nothing, because the restore leaves the from-paths and marker clean. Correct apart from F1.
- Rename pairing of identical blobs after `git mv _lym sub/_lym`: tried two `.gitkeep` files and three same-content yaml files with different basenames. Git 2.53 paired every one to its matching path. Correct on this git version.
- `DropLocal` act loop with a commit made in the hook: refused, both commits stay, and the re-run tags and moves the branch. Correct for that window. A window is still open after the re-read (F2), and a refusal comes after untracked files were already removed (F5).
- `requireTipStands`: a failed `CurrentSHA` is wrapped and returned. Correct.
- `keepArchiveTag`: tried absent tag, tag on the same commit, tag on another commit. `tag_created` is appended only when the tag is created. Correct.
- `weftEndedCandidates`:
  - No board dir: none, nil.
  - No slugs: none, nil, with no board read.
  - `ErrNoUpstream`: none, nil.
  - Any other error: returned. `readWeftEnded` sets `EndedErr`, which `fabriccore/pull.go:305` and `boltpull.go:104` act on. `pushclassified.go:985` returns it.
  
  Correct. The new test row does not reach this code (F3).
- `judgePruneCandidate` and `pruneGroups`:
  - force: nothing protects.
  - Dirty: protected.
  - DirtyErr on an owned candidate: protected, so `pruneGroups` skips it and no Force/Fallback removal happens.
  - DirtyErr on an unowned candidate: ownership text kept.
  - Not Exists: `applyStalePairProtection` returns before the probe.
  
  Correct.
- `applyStalePairProtection` with a status error: `DirtyErr` is set and `Dirty` stays false. Correct.
- `reconcileForRemove`:
  - `ErrRemoteNotConfigured`: unreachable.
  - Any other error, including a missing records repository: fails.
  - nil: reconcile runs.
  
  Correct as written. The test builds a different case from the one its name describes (F6).
- `PruneLedger` and `ledgerEntryOwesWork`:
  - The four owed fields keep the entry, in the pre-check and in `Update`.
  - Inside `Update`: `!found` returns keep false, and the remove of a missing file is ignored.
  - A changed `Worktree` is kept.
  - Recreated worktree: `stillGone` false, kept.
  - `worktreeGone` error: `Update` writes nothing and the error is joined.
  
  Correct.

**Findings**

F1 — MEDIUM, design, `internal/fabriccore/anchor.go:23-38` (called from `internal/fabricengine/anchorchange.go:238`)
- The resume refuses the unstaged states the move and its own undo leave, so the recovery the code promises is blocked.
- Example: the index is reset but the worktree is still moved. The refusal wrongly calls these "changes the interrupted anchor change did not make".
- I reproduced it in a throwaway repo: `git mv _lym sub/_lym`, then `git reset -q HEAD -- _lym sub/_lym`. Status then shows ` D _lym/...`, `?? sub/_lym/...` and `?? .lym-anchor`. The rule counts each ` D` and `??` entry as unaccounted.
- Two real paths reach that state:
  - A kill inside `git mv`, which renames worktree files before it writes the index (`anchormove.go:105`).
  - A failed undo where `restoreMovePathsToHead`'s `git reset` succeeded and `checkout --` failed (`destroy.go:2715-2731`). The error then says "the record stands, run X to recover it" (`anchorchange.go:582`), and X now refuses.

F2 — MEDIUM, design, `internal/fabricengine/originreconcilemoves.go:298-311` and `internal/fabricengine/destroy.go:2480-2483`
- The tip re-read takes no lock and `ResetKeep` takes no expected old value. A commit made between `requireTipStands`'s `CurrentSHA` and `ResetKeep` is still moved off the branch with no tag.
- The record's fix asks for "reset with an expected old value, or re-read HEAD under the lock". This narrows the window but does not close it.

F3 — MEDIUM, design (test does not pin its fix), `internal/fabricengine/broadsync_test.go:348-363`
- `ReplayStopsWhileOriginsBoardTipIsUnreadable` hides the Bolt `.git`. `PushPairAnchored` then fails earlier, in `fetchBoltBranch` (`pushclassified.go:910`, body at `1007-1020`): `UpstreamSHA` returns a non-`ErrNoUpstream` error, so `board.Fetch()` runs on a directory that is not a repository and fails.
- The push stops before `weftEndedByOrigin` (`pushclassified.go:984`). The row asserts only `err != nil`, so it passes on the old code too and never reaches `weftEndedCandidates`.
- The pull path at `pull.go:461` has no test.

F4 — LOW, design, `internal/fabriccore/anchor.go:29-30`
- A staged addition under the new anchor's names, or a staged deletion under the old one, made by a writer after the kill counts as the move's own.
- The restore then unstages and `git clean`s it (`destroy.go:2715`, `2733`). A file `git add`ed under `<to>/_lym` after the kill is deleted with no refusal.

F5 — LOW, design, `internal/fabricengine/destroy.go:2467-2482`
- `requireTipStands` runs after `removePath` has deleted the records checkout's untracked files.
- A tip refusal therefore leaves the branch unmoved with those files already gone (`path_removed` is recorded). The refusal should come before the removal.

F6 — LOW, consistency, `internal/fabriccli/removeorigin_test.go:60-78`
- `TestReconcileForRemove_FailsOnAnOriginRemoteItCannotRead` builds a hub with no records repository, not an unreadable or damaged config.
- So it pins that a missing records repository now fails the removal, where before it read as an unreachable origin. The name and doc describe a different case.

Throwaway repository created and removed: `.scratch/gitcheck-code-correctness`.

**Tool calls**
1. Throwaway-repo setup, refused by the redirect guard before running. Needed to test git rename pairing, which nothing in context showed.
2. Throwaway-repo `git mv` pairing check. Same reason.
3. Status after an index reset with the worktree still moved. Needed to show which status letters a half-move leaves.
4. Removed the scratch repo, and read `fetchBoltBranch` and its call site in `pushclassified.go`. The manifest had only lines 960–1003, so I could not tell which board read runs first.
5. `pushclassified.go` 880–924. Needed to confirm `fetchBoltBranch` runs before the replay on the push path.
