```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points and `Added after Discussion` entries of the decision record (the code-scope lens).

**Decisions (board entry `## Goal` points, plus the added entries)**
- G1: the value-rename step renames `default` and numbers 1 to 26 in each walked worktree's beam.yaml.
- G2: it does the same in every board entry that holds an account value, with or without run_settings, committed with the run_settings rename.
- G3: a number above 26 is left as it is.
- G4: on a hub that sets `claude.account_letters`, the hub-wide step first adds each letter the renames will write and the list lacks.
- G5: a rename whose letter the committed list lacks waits for a later walk.
- G6: no machine file is touched.
- G7, "Exports: nothing new": no new export to other parts.
- A1 (parent, "Lettered accounts wait for config-version-skew"): orders the code parts after config-version-skew. This is board and task ordering, so no diff change is expected.
- A2 (arbiter, F15): deletes an Open risks bullet from the record. This is a record edit, not a code change.

**Per change → decision**
- C1, `internal/boardengine/runsettings.go:16-70` (`EntrySettings`, `RewriteRunSettings`→`RewriteEntrySettings`, visits account-only entries) and `boardengine/doc.go:86` → G2. The decision text itself names the reason: `RewriteRunSettings` passes over entries with empty run_settings.
- C2, `dobbyengine/accountrename.go` `legacyAccountRename`, `AccountLetterList.Holds`, `RenameEntryAccount` → G1, G2, G3, G5.
- C3, `dobbyengine/accountrename.go` `RenamedAccountLetters` → G4.
- C4, `dobbyengine/reinterpret.go` `RenameWorktreeValues` (letters, held, account keys) and the `retiredMeaning` case → G1, G3, G5.
- C5, `dobbyengine/doc.go:369-373` and the `reinterpret.go` file header → forced by C2 to C4.
- C6, `hubreconcile/accountletters.go` (`hubAccountLetters`, `addRenamedAccountLetters`) and its call in `reconcileHubWide`, `walk.go:295-301` → G4.
- C7, `walk.go` `reconcileWorktree` letters/held (`walk.go:434-459`, `479`) → G1, G5.
- C8, `walk.go` `carryMovedRunSettings` (`walk.go:491-534`) → G2, G5. The mail wording "account fields included" is forced by G2.
- C9, the `ensure` skip log (`walk.go:89`) and the `walkHub` and `reconcileHubWide` doc comments → forced by C6 to C8.
- C10, `hubreconcile/doc.go:54-62` → forced by C6 to C8.
- C11, `seam_enforcement_test.go` allowlist (`beamsetting`, `yamlengine`) → forced by C6's imports.
- C12, `pattern/PATTERN-config-layers.md:202` → forced. The record's Constraints say the value-rename step "PATTERN-config-layers names, which this change extends", so the rule document goes stale without the edit.
- C13, the tests (`accountrename_test.go`, `reinterpret_test.go` rows, `accountletters_integration_test.go`) → forced by C2 to C8. They also carry the record's tier1 acceptance criterion.

**Per decision → changes**
- G1: C2, C4, C7.
- G2: C1, C2, C8.
- G3: C2, C4.
- G4: C3, C6.
- G5: C2, C4, C7, C8.
- G6: built by omission. No hunk writes a machine file, and `hubAccountLetters` reads with `Dirs{Board}` only, so the machine layer, which needs both Board and Anchor, is never stacked.
- G7: the new exported Go symbols (`RewriteEntrySettings`, `EntrySettings`, `RenameEntryAccount`, `RenamedAccountLetters`, `AccountLetterList`) are consumed only inside this part's packages. No new export reaches another part, so this is consistent.
- A1: no diff change needed, and none made.
- A2: no diff change needed, and none made. The record's `## Open risks` section is already empty (`decision-record.md:79`).

**Findings**

None. Every change traces to a goal point or is forced by one, every goal point is built by at least one change, and no commit carries a `Pattern-Departure:` trailer that needs judging.

One note outside this lens, for the code-correctness lens: G5 asks about the *committed* list. `reconcileWorktree` reads the list from the board's working copy (`walk.go:434`, via `hubAccountLetters` → `configengine.TopLevelValue`), whether or not the hub-wide step committed in this walk.

Tool calls: none.
