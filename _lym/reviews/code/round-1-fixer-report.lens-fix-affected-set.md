```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the F1/F2/F3/F5 fix (commit 19d7d6b20).

Findings left unchecked: none. F4 was not checked because it is a decision finding left unfixed.

- F1: every caller of `scalarSetTag` is covered by the central change (`set.go:288`, `set.go:627`, `layers.go:296`). The `"!!null"` callers (`set.go:530`, `set.go:929`) are unaffected.
- F5: the three sentences are reworded, and I found no further stale "entry's tag" sentence in code or docs.
- F2: `SetValues`' plain-leaf branch is the only set site I found that took the tag from the existing file.
- F3: the row was added.

Findings:

1. **LOW**, `internal/yamlengine/set.go`, the new `else if ... splitPerNameEntryKey` branch in `SetValues`' plain-leaf path.
   - `entryLeaf` can be a sequence node, because `perNameEntryLeaves` also collects list paths. The branch takes its `.Tag` without checking `Kind`.
   - Case: with `perNameMappingTemplate`, existing `profiles: {wide: {tags: oops}}` (a hand-written scalar under a list key, on a name the template lacks), set `profiles.wide.tags=5`.
   - `leafTag` is then the list node's `!!seq`. `5` resolves to `!!int`, so `scalarSetTag` keeps `!!seq` and the leaf is marshalled as a `!!seq`-tagged scalar. This is traced from the code, not run.
   - It also contradicts the doc's "under the template entry's tag or as a flow list", since `setPerNameEntryLeaf` checks `leaf.Kind == yaml.SequenceNode` first.
   - It needs an already malformed file. Taking `entryLeaf.Tag` only when `entryLeaf.Kind == yaml.ScalarNode` avoids it.

2. **LOW**, `_lym/landing/summary.md`: the fixer rewrote `## Change`, but `## Tests` still names only the earlier `TestSetSparse` and `TestDispatchSet` rows. It omits the added fraction-refusal row, the `port=abc` row and the three `TestSetValues` rows.

Side note for the proposal lens: `SetValues` now also ignores a `!!float` tag that the existing file holds on a key the template spells as an integer but the loader decodes as a float (the batcher `budget` is `*float64`). A fraction there is now refused, as `SetSparse` already does.

Tool calls beyond context:
- `git grep` for tag-rule wording: it failed on a bad pathspec and read nothing.
- `git grep` for the callers of `SetValues`, `SetSparse` and `applyExistingOverrides`: my context held only the `internal/yamlengine` hits.
- `git grep` for integer-valued template keys: my context held only the beam float key.
- `git grep` for tag-rule wording, repo-wide: my context covered only `internal/yamlengine`.
