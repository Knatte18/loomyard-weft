```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: no findings. I checked three sets, each with one search.

- **F1 (writers that can leave a zero-length layer file).**
  - `yamlengine.RemoveKeys` has two non-test callers, `Unset` and `configsync.go:451`. The second feeds `configsync.go:427-428`, which already substitutes `SparseBaseHeader` when the result is whitespace-only.
  - The writers in configengine are all `AtomicWriteBytes` calls: `set.go:113`, `154`, `179`, `247` and `edit.go:91`, `213`, `273`. Of these, only `Unset` could write zero bytes after a key removal. The `Set` and `setSparse` merge paths always keep the keys they were given.
- **F5 (restore writes).** Both restore sites, `edit.go:213` and `edit.go:273`, are covered by `restores` rows. The three rows are the refused machine save, the refused local save, and the empty write over a pre-existing file.
- **F2, F3 and F6 (callers of `gateslot.ConfigFiles`).**
  - The callers are `hubgeom/gateslots.go:28`, `gateslot/config.go:241` and `301`, `gatecli/farm.go:167`, and the new helper.
  - The helper is used in both reread passes and in the start-up refusal. The `DrainFiles` call at `farm.go:167` and the `hubgeom` call only list files and read no content, so neither needs the empty-file check.

Tool calls:
1. grep for `RemoveKeys(`, writers in configengine and `ConfigFiles(`: set-premise searches for F1, F5, F2, F3 and F6, which my context did not hold.
2. read of `configsync.go` lines 425-455: to see whether the second `RemoveKeys` caller can write an empty file.
