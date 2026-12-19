```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to a goal point of the board entry and each goal point to the changes that build it.

**Decisions** (the board entry's `## Goal`; the record has no `Added after Discussion` entries)
- G1: compute each Finalize's merge base, changed-path set and conflict check once, and pass them down.
- G2: answer the remaining reads through the in-process go-git reader in `internal/gitrepo`.
- G3: keep writes, merges and pushes as git processes.
- G4 (Done when): the tier1 git census of `internal/loomcli` falls by at least 1,000 from 5,058, with no test dropped.

**Per change**
- C1: `internal/gitrepo/treereads.go`, `ChangedPaths` plus `changedPathsInProcess` (in-process tree diff) → G2.
- C2: `internal/gitrepo/merge.go`, process-wide `MergeTree` answer cache → G1's conflict check. It is built as a process-global cache in `gitrepo`, not as one answer per Finalize passed down, so it also reaches callers outside Finalize (see F3).
- C3: `internal/fabricengine/parenttips.go`, `runParentTips` and `HeadHoldsCommitsNotIn` moved to `IsAncestor` → G2.
- C4: `internal/landingshed/finalize_reads.go` and the `assembleFinalize` line in `internal/landingshed/finalize.go`, `changedPathsOnce` → G1's changed-path set.
- C5: `internal/gitrepo/parity_test.go`, the new `ChangedPaths` parity step → forced by C1.
- C6: `internal/gitrepo/doc.go`, the `treereads.go` file header, the `MergeTree` doc and `pattern/PATTERN-gitrepo-client-boundary.md` → forced by C1 and C2.

**Per decision**
- G1: C2 builds the conflict check and C4 the changed-path set. No change builds the merge base; see F2.
- G2: C1 and C3.
- G3: no change needed. `MergeTree` and fetch still run git; the diff moves no write, merge or push in process.
- G4: no change shows it met; see F1.

**Findings**

- **F1 — BLOCKING, scope**
  - Location: the whole diff against the decision record's `## Done when`.
  - Summary: the Done-when target is not met.
    The change description reports 4,721 and 4,718 git processes in the tier1 census of `internal/loomcli`.
    That is a fall of at most 340 from 5,058, where the board asks for at least 1,000.
    Of those, 1,861 are not marked as fixture setup.
    The census still counts 315 `rev-list`, 146 `status` and 127 `fetch` processes from production code.
    No commit message carries a figure for the target.
  - Evidence: `_lym/landing/summary.md`, `## To check`; `_lym/discussion/decision-record.md`, `## Done when`; the commit messages of `01ccb3803..HEAD`, none of which carries a census figure.
  - Fix: cut the remaining repeated reads until the target is met, or defer the shortfall to the parent for a ruling.

- **F2 — LOW, scope**
  - Location: `internal/landingshed/straylymdirs.go:52`, `internal/landingshed/autorun.go:85`, `internal/landingshed/parentmerge.go:38`.
  - Summary: G1 asks that the merge base be computed once and passed down, but the diff leaves it read again at each step.
    `strayLymStop` and `autorunStop` each call `BranchPoint` with their own `deps.MergeBase` closure, and `readMergeBefore` reads it a third time.
    The summary's "The merge base needed no change" stands only because `Fabric.MergeBase` already answers in process (`internal/fabricengine/warpforward.go:48`), which spawns no git process.
  - Evidence: the files and lines named above.

- **F3 — LOW, scope**
  - Location: `internal/gitrepo/merge.go:373`, the `MergeTree` cache.
  - Summary: G1 asks for a per-Finalize answer that is passed down.
    The diff instead keeps `MergeTree` answers for the life of the process, for every caller.
    That includes `websterengine/gitwrap.go:223` `parentMergeRejection` and `fabricengine/dirtiness.go:63` `mergeChangesNothing`, which are not Finalize reads.
    A change to merge config or attributes made while the process runs is therefore missed by those callers too.
    The merge.go doc comment admits this, but no goal point licenses widening the change past Finalize.
  - Evidence: `internal/gitrepo/merge.go` MergeTree and mergeTreeAnswers; `websterengine/gitwrap.go:223`; `fabricengine/dirtiness.go:63`.

Tool calls:
1. Grep for the definition of `BranchPoint`, `Fabric.MergeBase` and the callers of `deps.MergeBase` in landingshed. My context lacked them, and they decide whether G1's merge base is computed once or still re-read.

I created no throwaway repository.
