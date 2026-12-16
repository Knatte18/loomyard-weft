```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs and sets.

**Sets left unchecked** (no search of their own): F1, F3, F4, F5, F11, F12, F15, F16, F17, F18, F19, F21. I searched F2, F6, F9, F10 and the review-pair texts.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, Testing paragraph. It still holds the literal placeholder `TESTING_STATE`, so F23's "replace with the state of the tests" is not done. Evidence: the fixer's edit wrote that token, and no later edit replaced it.

2. **MEDIUM**: `contracts/recipes/sampler-recipe.yaml:25-27`. It still says `sampler.land` is a gate "which the seeding sets false for a task that reviews a branch". The F9 fix removed that seeding (`seededSettings`), and the F9 `fix` key named the recipe comment as one to update.

3. **MEDIUM**: `docs/overview.md:1534`. It still says "its run is seeded with `sampler.land` off". No seeding sets it now; `samplerSettingLookup` answers it in the review pair.

4. **MEDIUM**: F6's guard has a twin. `pushOwedForCatchUp` (`internal/battencli/catchup.go`, around line 438) pushes the standing pair through `seams.Push` and can start its pusher through `seams.Start`.
   - It is a batten path that can read the board, but only the origin record mark guards it (`PushPairAnchored`, `runpusher.Start`).
   - For an add killed before the record, the case F6 names, a resume's catch-up can therefore still send the records under the author's branch name. F6 guarded only `startRunPushers` and `dobbyRunViews`.

5. **LOW**: `internal/pairteardown/doc.go:218`. It says `IsReview` tells "from its origin record or its board entry". It now also reads the run's review record. The same section says only a landed review is removed over uncommitted paths under a snapshot tag, but `removalOf` now does that for a forced removal too.

6. **LOW**: `internal/battencli/teardownpush.go`, `teardownPushSeams` comment. It says "A review pair pushes nothing and never reads level", then "With git or pushes off ... the pair reads level". In the code, `pushesOff()` comes before the review check, so with pushes off a review pair does read level and the row removes it locally.

7. **LOW**: F2's record can still be lost on the cancel path.
   - `internal/battencli/cancelcmd.go:389` calls `removeRunRecords`, which deletes the run directory before the records commit and writes nothing back. The fix added write-back only to `clearDoneRun`.
   - With the pair and board entry already gone and that commit failing, a re-run of `cancel --remove` reads `IsReview` false.
   - I did not trace whether the re-run reaches the branch discard again.

**Tool calls** (none created a throwaway repository):
- `git grep` for review-pair and `sampler.land` texts: my context held no search of docs or recipes.
- `git grep` for child-recipe and run-directory removers: the cancel removal path was not in context.
- `git grep` for pusher starts: the full set of starters was not in context.
- Read `docs/overview.md`, `internal/pairteardown/doc.go` and the recipe header spans: not in context.
- Read the starter spans in `dobbydeps.go`, `catchup.go` and `tendercli/deps.go`: not in context.
