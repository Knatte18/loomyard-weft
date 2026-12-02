```yaml
lens: forced-edits
outcome: reported
```

The plan as written breaks one decided criterion: card 7's index row never reaches the records commit Finalize's push carries. The other findings are stale comments and undeclared constants.

1. **BLOCKING** (D5, card 7 and card 1): the commit Finalize's records push carries never includes the index row.
   - Card 7 writes the row in `pushParent` and assumes "Finalize's own status commit, which card 1 makes stage the kept directory, carries the row".
   - Finalize's commits do not go through `statusCommitPathspec`. Both `Deps.CommitStatus` (`internal/loomcli/landingdeps.go:147-148`) and `LandLocally` → `recordHeldLanding` (`landingdeps.go:1140`) call `commitRunStatus`.
   - `commitRunStatus` (`landingdeps.go:1069-1071`) stages only `shedrun.StatusRel(l, shedrun.SelfRunID)`. The records commit the landing holds back therefore lacks `_lym/kept/index-row.json` and `landing.json`.
   - D5's criterion "the row is in the commit Finalize's records push carries" fails. So does card 7's tier-1 row "the row is in the records commit".
   - No card lists `internal/loomcli#commitRunStatus`. The fix is to stage `shedrun.KeptDirRel()` there when the directory holds a file, with its doc and the `LandLocally` doc in `internal/landingshed/deps.go:175-185` updated to match.

2. **LOW** (D3, card 3): `internal/burlerengine/doc.go:49-52` (the "Parent-review asks" section) still says "Asks live in a never-tracked record that ParentReviewFilesOf locates". Card 3 changes only `parentreview.go`'s file comment and the `ParentReviewFiles` doc, so this package doc goes stale. Fix: add `internal/burlerengine/doc.go` to card 3.

3. **LOW** (D6, card 9): two verb lists that name the report verbs are missed.
   - `internal/reportengine/doc.go:1` reads "computes the read-only reports behind `lym report`: convergence, timing, cost, raddle and replies" and omits `landed`. No card lists it.
   - The `Command` doc comment (`internal/reportcli/cli.go:36`) carries the same list. Card 9 has `Command` under Edit, but its Intent names only the `Long` text, so the comment is easy to miss.

4. **LOW** (card 8, also cards 2 and 4): the cards add new members without `plan:` handles.
   - Card 8's Intent declares the constants `TreeEntryFile`, `TreeEntryExecutable`, `TreeEntrySymlink` and `TreeEntrySubmodule`.
   - Card 2's file-name constants and card 4's copy file-name scheme are unnamed too.
   - The rule is that every new member a card creates is declared as a `plan:` handle; at least card 8's four exported constants need `Create:` bullets.

Tool calls I made:
- `lym quarry resolve` over every existing glyph the cards list (two calls). My context had not confirmed their spellings. All resolved.
- Package clauses of the test files the handles target. Needed to check the `_test` units; all matched.
- A grep of fabricengine tests for exact `info/exclude` assertions, plus searches for `runFixReview` callers, report verb lists in docs, and claims that parent-review files are untracked. These were forced-edit sites outside my pre-read.
- A grep of how loomcli wires `CommitStatus` and `commitRunStatus`, plus the verb lists in `reportengine/doc.go` and `cli.go`. My context had not traced which pathspec Finalize's own commits stage.
