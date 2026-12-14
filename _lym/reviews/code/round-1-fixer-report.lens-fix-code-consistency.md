```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its siblings, docs, callers and sets (fix-code-consistency).

**Findings whose set was left unchecked or incomplete:** F3, F7, F5, F1.

1. **MEDIUM. F3 outsider-mark copy (`recur.go`, `fileRecurringTask`).** The recurring filing is now a new setter of `outsider_text`, but the lists of who sets it were not updated and are now false.
   - `internal/boardengine/task.go` (`OutsiderText`): "Only an intake import, an intake strand's write and a merge set it".
   - `internal/boardengine/store.go:424`: "an intake import, an intake strand's write and a merge set it".
   - `internal/boardengine/doc.go:437-442`: the `outsider_text` paragraph names the import, the intake strand and the merge as setters, and no filing.

2. **LOW. F7 triage docs.** Only `dobbyengine/doc.go:868` and `beamcli/doc.go` gained the exclusion. These siblings still say every open note is read:
   - `internal/dobbyengine/triage.go:35`, on `TriageDeps.Notes`: "Notes reads every open board note".
   - `internal/dobbyengine/triage.go:164`: "Read holds every open note under the dobby's beam whose chain read, whatever its labels."
   - `internal/dobbyengine/doc.go:883`: "the read notes being every open note under the beam whose chain read". This file is at the 1000-line cap, so edit the line in place.

3. **LOW. F5 rename refusal.** The new "too long for the recurring note it renames" clause went into the doc comment of `Store.Rename` only. The exported `Board.Rename` comment in `rename.go` carries the same refusal list ("It also refuses a target that is empty, longer than MaxSlugLength, or already an entry's slug. / So it does a target holding a path separator or \"..\".") and lacks it.

4. **LOW. F1 gate and the intake agent.** `checkRecurChanges` now refuses the intake strand folding an issue into a recurring note, since a fold changes `body`. `judgeIntakeChange` still allows that fold ("passes one that ... is the import of importedIssue folded into a note"), so its doc comment now overstates what passes. My earlier grep of `contracts/` found no intake stencil that says a recurring note is no fold target. The refusal itself is correct.

The other sets agree:
- **F2:** the row's order, the overview table and the test table match.
- **F4:** the done-note clause is in `recurDue`'s comment, the board doc and the overview.
- **F5:** `renameSlug` and `Rename` are the only slug-changing paths besides upsert, which validates.
- **F6:** the refusal list is updated in both places.

Tool calls (5; no throwaway repository created):
- grep of triage-exclusion wording: the context held only the two doc lines the review named.
- grep of `outsider_text` setter descriptions: the context had the symbol hits but not the descriptive sentences.
- grep of slug writers, park-rule twins and the `recur` help: needed to find any other slug-changing path.
- grep of action-row and seam enumerations: needed to find other lists of rows or `Deps` seams.
- `sed -n` of `doc.go:436-450` and `task.go:93-99`: the full outsider paragraphs were not in context.
