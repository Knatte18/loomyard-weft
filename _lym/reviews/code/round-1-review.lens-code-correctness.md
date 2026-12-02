```yaml
lens: code-correctness
outcome: reported
```

Task restated: lens code-correctness, running each added or changed function or branch on a concrete input.

**Lens list (function or branch: case run, verdict)**
- `moveAcrossModules`, hub base `loom.yaml` holding only a `discussion:` block, `motif.yaml` absent: `withLead` gives the sparse header plus the moved units, and `loom.yaml` becomes the header-only base. Correct.
- `moveAcrossModules`, worktree `tapestry.yaml` over a board dir: the file is removed. With `RemoveRetiredStubs` unset, the hub `tapestry.yaml` becomes the stub. With it set, the stub is removed. Correct.
- `moveAcrossModules`, hub `tapestry.yaml` already a stub: `AreaLeafMoves` returns an empty table, so nothing moves and a second run is a no-op. Correct.
- `moveAcrossModules` apply order: new files are written before old ones. A mid-loop write failure leaves partial files; the walk restores them via `snapshotConfig`. The `lym config reconcile --apply` worktree path has no restore. That behaviour was already there. Correct for the walk.
- `AreaLeafMoves` and `collectLeafMoves`: `tapestry` whole (empty `area`) yields a leaf table, and a scalar `loom.discussion` lands at `discussion.model`. Correct.
- `MoveBetween`, old leaf path where the new file already holds a mapping: **wrong, see F1**.
- `MoveBetween`, old leaf under a scalar in the new file: **a hard error, see F1**.
- `MoveBetween`, null leaf, new-wins leaf, emptied source, alias inlining: correct, and the unit rows cover them.
- `MovedAwayName`: `discussion.x` maps to `motif.discussion.x`, and `discussion_max_bounces` is not caught by the `discussion.` prefix. Correct.
- `ValidateLocal` and `Set` moved-away refusals, and `refuseMovedAwayEdit` in `editOne` and `copyStagedToHub`: correct. The file is rolled back after the editor save, and the hub copy is refused before the write.
- `PrepareRunSettings` and `refuseMovedAcross`, retired module with a non-empty object, or a moved-away leaf: refused naming the new key. Correct.
- `PrepareRunSettings` and `refuseMovedAcross`, empty moved-away area (`loom: {discussion: {}}`) or empty retired object (`tapestry: {}`): **wrong, see F2**.
- `MoveSettings` and `crossMoveTable`: the cross table runs first, then each module's own table nests flat names. Correct.
- `checkProfilesWrite` and `checkProfiles`: the write check refuses and the read check moves in memory and writes nothing. Correct apart from F2's empty-area case.
- `snapshotConfig` and `restoreConfig`: they cover the `tapestry` config and local files through `CrossMoves`, and `loom`'s are already covered. A failed walk restores them and removes created files. Correct.
- `reconcileWorktree` and `reconcileHubWide` file lists (`appendMissing`): removed and created files from the pass reach the commit, each listed once. Correct.
- `ReinterpretJacquardBlocks` and `jacquardSettings`: `motif` is deleted whichever of the block move and the reinterpretation runs first. Correct.
- `LoadConfig` filling `Discussion` from `LoadMotifConfig`: correct once `motif.yaml` exists, because the hub walk seeds it. A clone, or `lym fabric reconcile`, without `SeedDefaults` creates it only when there is a value to move. This is the same absent-base behaviour `loom.yaml` already has, so no finding.

**Findings**

- F1, MEDIUM, design. Location: `internal/yamlengine/move.go` (`MoveBetween`, the `findValueNode(toRoot, change.New) != nil` branch and `parentMappingOf`). Summary: a scalar old leaf whose new path is already an area in the target is silently dropped as "new set". D2 says the scalar should be nested by the module's own table, so `tapestry.plan: opus` is lost when `jacquard.yaml` already holds `plan.max_bounces`. Conversely, an old leaf under a path where the target holds a scalar (target `plan: x`, old `plan.max_bounces`) makes `parentMappingOf` return an error. That error fails the whole reconcile, since `moveAcrossModules` returns it as a `FileError`. Evidence: the `MoveBetween` loop (`move.go`, diff lines 122-137); the D2 "new leaf path already set" wording.
- F2, MEDIUM, design. Location: `internal/configreg/runsettings.go` (`refuseMovedAcross`, and `PrepareRunSettings`'s unregistered-module branch). Summary: a settings block holding an empty old area is refused on a read path, though D4 and D5 say reads never refuse an old name. The cases are `{"loom":{"discussion":{}}}` and `{"tapestry":{}}`. `MoveRunSettings` has no leaves to expand, so the empty area stays. `refuseMovedAcross` only recurses into non-empty maps, so the empty `discussion` falls to `movedAcrossName` and is refused. `tapestry: {}` now falls to "module not registered", whereas it was silently dropped as an empty object when `tapestry` was registered. This hits `checkProfiles` and the run seed, so such a profile or entry halts a run, and the second walk does not fix it. Evidence: `refuseMovedAcross` (`runsettings.go`, diff lines 287-299), the `!ok` branch of `PrepareRunSettings`, and the `MoveSettings`/`crossMoveTable` leaf expansion.
- F3, LOW, design. Location: `internal/configreg/runsettings.go` (`movedAcrossName` and `RetiredModules`). Summary: `RetiredModules()` calls `Modules()` and every `Spec()` on each call. `refuseMovedAcross` calls it once per leaf key through `movedAcrossName`, and `CheckSettingKey` does too. A large profiles set therefore rebuilds every module spec per key. Correct output, wasted work. Evidence: diff lines 303-345 of `runsettings.go`.

**Tool calls:** none. The inherited context already held every diff and file I used. No throwaway repository was created.
