```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F8 change set (commit `2b7b6b6be`).

no findings

- **Other copies of the name:** the fixer's grep over `internal`, `cmd` and `docs` shows no second production declaration of `pane_memory_max_mib`. What remains is the yaml struct tag, which must stay a literal, plus comments and test text. Nothing still refers to the deleted `reedModule` or `paneMemoryMaxKey`.
- **Surrounding text:** the `keynames.go` file header ("gate.yaml key paths") still matches the file with the reed block gone. The new `PaneMemoryMaxKey` doc comment agrees with the `PaneMemoryMaxMiB` field doc.
- **Rendered line:** `carriedCapKillLine` still names `reed.pane_memory_max_mib`, because `ConfigSpec().Name` is `"reed"`.

Tool calls made: none.
