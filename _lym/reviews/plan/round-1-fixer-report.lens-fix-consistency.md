```yaml
lens: fix-consistency
outcome: reported
```

**Task:** check the fixer's plan edits for agreement with their surroundings (fix-consistency lens).

1. **MEDIUM.** Card 18, `TestPushAndFetchFlow`, now says "Retry is no step".
   - This contradicts D6 (`decision-record.md:168`), which lists the push and fetch flow as "push, leased, retry, round, destination, …".
   - The added entry at line 249 says "D6's gitrepo push flow stand as written".
   - The plan does not acknowledge the departure.

2. **MEDIUM.** Card 23 step 3 and the overview's 7fb00112a decision now leave `newBareRemote`, `newRepoWithRemote`, `cloneFromBare` and `featureClone` in place.
   - This contradicts D5 (`decision-record.md:130`): the rig "replaces every near-parallel builder of the package's test files".
   - Card 23 still cites D5 for the rig.
   - "`TestPush` … stay as they are" (step 1) also departs from line 249, "leaves the push tests that commit added or changed to the push flow's fold on D7's terms".

3. **LOW.** Card 2's `stopEnding` bullet, "Each moved choice's caller hands `stopEnding` the core's `Stop`".
   - `stopEnding(ctx, producer, s)` carries no log fields.
   - `finalize.go:760` (the parent-side merge failure, moved to `ParentMergeOutcome`) calls `stuck(..., "error", mergeErr)`. `finalize.go:1546` also passes `"error", err`.
   - Routed through `stopEnding`, the warning loses its `error` field.
   - The card says caller-built errors are kept for fail and transient only, not for stuck fields.

4. **LOW.** Card 23 step 7 names "the `TestLocalWritesFlow` step that holds the merge-tree check".
   - Card 18's `TestLocalWritesFlow` bullet (commit, stage, merge, replay, history writes, reset, own-branch local half) requires no tented merge-tree step.
   - Step 7 renames the holder unconditionally, although step 1 deletes the test only if a flow step holds its rule. The `PATTERN-single-repo-hub` sentence in the same step is conditional.

5. **LOW.** Stale scope statements beside the new edits:
   - Card 21's "This card touches the package's `_test.go` files, its `doc.go`, and production code only by deleting…" and its ImpactSummary omit the new `pattern/PATTERN-run-fsm.md` edit. The sentence also omits the `followup.go` comment edit.
   - Card 23's ImpactSummary ("Test-only across internal/gitrepo's test files and doc.go") omits the two `pattern` files, although its Intent's scope sentence was updated.

Tool calls (2 of 6):
- I grepped `decision-record.md` for D5, D7, D10, retry and PATTERN entries, because my context held only parts of the record.
- I grepped `finalize*.go` for `stuck(ctx` calls that carry log fields, because my context did not show those lines.

I created no throwaway repositories.
