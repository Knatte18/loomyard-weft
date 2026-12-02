```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's changed code through the correctness lens (concrete inputs, call failures, callers, test sensitivity). I made no tool calls.

Findings:

1. **MEDIUM** — `internal/hubgeom/tasksetting.go#parentOfChain` (F12: `MergeTask` mark dropped from the place literal).
   - **Defect:** a merge task whose board entry is gone now lands through its beam's mode, which loses the true merge.
   - **Evidence:** `parentOfChain` serves only slugs the board lacks. Before the fix, `head && darnengine.IsMergeTaskSlug(slug)` gave such a head `MergeTask` true, with the beam as its second place and `Entry` false. `isBeamMergeTask` passed it, so `LookupPullRequest` returned merge-in. Now the head has `MergeTask` false, so the lookup reads the beam's own value (review, off or trail) and squashes through a pull request.
   - **Reachable case:** a board entry removed after the merge task's worktree and run were made, but before Finalize. The finding's "parent is a task pair" case is closed, but this one is opened.
   - **Unverified:** whether a merge task's board entry can vanish before it lands (board tidy or hand removal). If it cannot, this is a non-issue. The fix could keep the head's `MergeTask` mark and tighten `isBeamMergeTask`, or the parent-is-beam check could be made to tell a beam from a task pair.

2. **LOW** — `internal/dobbyengine/land.go#landBeam` (F3 condition `record.Land != nil && (ReviewWait || !Refused)`).
   - **Defect:** the guard also silences the review notice after a parent-owner notice.
   - **Evidence:** `postLandNotice(..., LandState{})` for `ParentOwner` records the same closed shape: neither `Refused` nor `ReviewWait`. A later awaiting reading is then suppressed, though no landing was asked for.
   - **Likelihood:** the parent's owner is unlikely to change while a review is open, so this is cosmetic.

Everything else held when run step by step:
- `landAdmitsStrand` and `land`: `""` is admitted, `ly:b:orch` is admitted, `ly:b:driver` and an unparseable name are refused. The dobby's `Land` seam passes `""`.
- `recordedPullRequestUpdatable` and `openForReview`:
  - nil API or origin missing: reports updatable, so `prUpdate` gives its own refusal.
  - Status failure: `rerunRefusal`.
  - Closed or merged: left as is, then `judgeRecordedPullRequest` refuses.
  - `prOpen`/`prUpdate` failures: the wrapped refusal carries the "then run … again" suffix.
- `RenameRunSettingsValues`: the merge-in delete runs on the shared map, the line is appended after the rename loop, and an empty `beam` map stays valid.
- The red-check showed every added test failing against its break: the F1, F10, F11, F14, F3, F7, F4 and F6 rows.
- `TestLookupTaskSettings` merge-in-in-run_settings row (F14): no break was made for it, so it is not red-checked.

Throwaway repositories created: none.

Tool calls: none; the context already held every file in its changed form.
