```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. On the sparse write path (`SetSparse`, `internal/yamlengine/layers.go:294`), text set on a boolean template leaf is written as plain text. Pinned by `TestSetSparse` row "text set on a boolean template leaf is written as text" (`internal/yamlengine/layers_test.go:134`).
2. On the full-base write path (`SetValues`, `internal/yamlengine/set.go:276-280`), a value the tag cannot decode takes its own tag and its style is reset. **None.** Every `TestSetValues` row that touches a tag change has a null leaf or a spelled null (`set_test.go:272-287`). The boolean rows at `set_test.go:173,180` set `false` on a boolean leaf, which is the kept-tag case.
3. Text, or a float, set on a numeric template leaf (`abc` or `1.5` on an int leaf) is written under its own tag. **None** on either path. The only int row is "int tag is kept from the template" (`layers_test.go:131`), which is the kept case.
4. A boolean or number on its own typed key keeps the tag. Pinned by `layers_test.go:131` ("int tag is kept") and `set_test.go:173/180` (`squash=false`).
5. A number set on a string leaf stays a string. Pinned by `layers_test.go:132` ("string tag quotes a number-like value").
6. A spelled null, and a set over a null leaf, resolve their own tag (unchanged). Pinned by `set_test.go:272-287`.
7. Per-name entry leaves (`setPerNameEntryLeaf`, `set.go:610`) now get the same tag fallback. **None** for a value the entry tag cannot decode.
8. `lym config beam --set autonomy=unattended` lands in a hub worktree and reads back. Pinned by the new `TestDispatchSet` row (`internal/configcli/configcli_test.go:38-46`). Its ok envelope is gated by `setChecked`, which runs `dobbyengine.LoadConfig` and with it `checkTaskSetting` (`configcli.go:286-301`). It also decodes `beam.yaml`'s `autonomy` to `"unattended"`.
9. A value a bool or numeric key does not take is still refused, now by the module's loader rather than by the explicit tag. **None.** No `TestDispatchSet` row, and no other test found by grepping for "would not load", sets an unparseable value on a bool or int key and expects the refusal. The `wantErr` rows at `configcli_test.go:567-648` cover unknown keys, flag conflicts and moved keys only.

**Findings**

- **MEDIUM**, class `design`, at `internal/yamlengine/set_test.go` (`TestSetValues`)
  - Summary: the new tag fallback on `SetValues`'s full-base path has no row, so breaking it would fail no test. That path is the leaf `Tag`/`Style` rewrite at `set.go:277-279`, used for a standalone or seed-only base. The cases are text on a boolean leaf, and text or a float on an int leaf.
  - Evidence: `set_test.go:272-287` (null rows only), `set_test.go:173,180` (bool-kept rows only), `set.go:276-280`.
  - Fix: add a `TestSetValues` row setting `squash=unattended` on `listKeyTemplate` (`squash: true`), with `contains` `squash: unattended` and `notContains` `!!bool`.
- **MEDIUM**, class `design`, at `internal/configcli/configcli_test.go` (`TestDispatchSet`)
  - Summary: the change moves refusal of a mistyped bool or numeric value from the explicit tag to the module loader, and no row pins that such a value is still refused and rolled back. The change description states this ("an integer key set to `abc` ... the module's loader refuses as before"), but no test holds it.
  - Evidence: `_lym/landing/summary.md:29-30`, `configcli_test.go:567-648` (no such row), `configcli.go:286-311`.
  - Fix: add a row such as beam `--set max_runs=abc`, or `autonomy=maybe`, that wants exit 1, an error containing "would not load after this write" and the file unchanged.
- **LOW**, class `design`, at `internal/yamlengine/layers_test.go` (`TestSetSparse`)
  - Summary: no row covers a numeric template leaf that cannot decode the value, such as `port=abc` (want `port: abc`) or `port=1.5` (want `port: 1.5`). The boolean row alone pins the fallback.
  - Evidence: `layers_test.go:131,134`.
- **LOW**, class `design`, at `internal/yamlengine/layers_test.go` (`TestSetSparse`)
  - Summary: no row covers the per-name entry-leaf path (`setPerNameEntryLeaf`, `set.go:610`) with a value its entry tag cannot decode, such as `profiles.x.budget=abc`.
  - Evidence: `layers_test.go:161-162` (refusal rows only).

**Tool calls**

1. grep of `set_test.go` and `layers_test.go` for tag and boolean rows: the context did not hold `TestSetValues`'s rows.
2. Read of `set_test.go:255-300` and the boolean-row lines: needed the null and tag rows' exact content.
3. grep of `configcli_test.go` and the other tests for "would not load" and `wantErr` rows: needed to know whether any test pins the write-check refusal of a mistyped value.
