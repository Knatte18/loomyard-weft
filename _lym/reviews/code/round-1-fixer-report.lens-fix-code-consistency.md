```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1, F2, F4 and F5 change set.

Findings whose set I left unchecked: none (F1 bare key names, F2 preset behaviour text, F4 "hub's side" lists, F5 preset spelling text).

1. **MEDIUM**: `docs/languages.md`, The preset: "A scalar value is spelled unquoted, since a config set reads its bare text, and the table refuses a quoted one."
   - The refusal covers only a key's own top-level scalar. `parsePresetSetting` checks `value.Style` only in its `yaml.ScalarNode` case.
   - Scalars inside a mapping or list may be quoted and keep their quoting, which the preceding sentence's flow values rely on.
   - The shipped table does this: `internal/langtable/languages.yaml` has `command: "{ [ -f node_modules/.package-lock.json ] ..."` and `inert_paths: ["*.md", "docs/*"]`.
   - `TestParse_APresetKeepsItsOrderAndRendersEachValueForAConfigSet` pins that quoting is kept.
   - The sentence needs to say that it applies to a value that is itself a scalar.

2. **LOW**: `internal/configcli/doc.go`, Presets: "A failed push does not stop the verb"; also `applyPreset`'s "A module committed whose push failed counts as written".
   - Only a `*fabricengine.PushFailedError` goes on.
   - `Bolt.Push` runs `pushClassified`, whose doc says a takeover or a `*fabriccore.Refusal` is returned as is, not as that type.
   - Such an error comes after the commit, yet still stops the preset with `failure()`'s "it is uncommitted" text.
   - The code matches the review's proposal ("keep stopping on any other commitErr"), so the sentences overstate it. I did not check whether a Bolt-side push can produce either error in practice.

No throwaway repository created.

Tool calls (3 of 6):
- `git diff` of the branch's added doc, langtable and `configcli.go` lines: my context did not hold the whole branch's text.
- `grep` for preset verb mentions and "The hub's side": my context had no repository-wide list.
- `PushRecorded` body and the `docs/overview.md` preset lines: neither had been read.
