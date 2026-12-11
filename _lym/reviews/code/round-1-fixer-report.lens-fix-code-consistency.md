```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F2–F4 change set.

**Findings whose set I left unchecked:** none. F3 is the only finding with a set premise. F1 is decision-class and was not fixed.

**1. MEDIUM: a directory cover no longer covers an unparsed target** (`internal/planparser/targetdirs.go`, `refUnit` guard and the new `RefCovers` branch)
- The new branch keeps only the identical-spelling case. An ancestor-directory cover used to match too, and no longer does.
- Example under `language: none`: card 1 edits `src/Core#Casing.Configure(double)`, and card 2 deletes `src`.
- Before the change, `RefScope(target)` gave a scope under `src`, so `RefCovers("src", target)` was true. It is now false, because the target maps to no unit.
- Such a plan is valid, since `checkDirectoryTarget` returns early under `none`.
- `conflictsWithEarlier` therefore loses the `apart` mark in the dag batcher. The dag batcher keeps the order edge, but the two cards may now share a batch. `renameBoundaries` loses the boundary.
- This breaks the `internal/batcher/doc.go` rule that a card deleting what an earlier card targets starts a new batch.

**2. LOW: the change description is stale** (`_lym/landing/summary.md`)
- Lines 12–14 say that `RefFile` makes the unparsed-ref call and that only the file read and file affinity ignore such a ref.
- The guard now sits in `refUnit`. An unparsed target also contributes no target directory, so it gets no directory affinity and no package or test context in the estimate. `RefScope` and the path seeder ignore it too.
- `RefCovers` has a new identical-spelling rule that the description does not mention, and the Tests section omits the new `TestRefCovers` row.

Checked and consistent: both seed consumers (`dotnetimpact.DeriveCards` and `importimpact`) widen to the whole scope on an empty seed, so `seedByPath` returning no `File` does not narrow a test run.

Tool calls (none of these were in my context):
- grep of `internal/gatecli` for seed field reads: how an empty seed is consumed.
- grep of `_lym/landing/summary.md` and the docs for unparsed-ref and cover-rule wording: sibling docs.
- grep of `internal` for seed consumers outside `planparser`: `gatecli` reads no seed fields itself.
- read of `_lym/landing/summary.md`: the whole change description.
- read of part of `internal/dotnetimpact/derive.go`: empty-seed handling.
- grep for `diskPathForRef`, `PathEntryPath` and `createdDirs` callers: other path readers of a ref.

No throwaway repository created.
