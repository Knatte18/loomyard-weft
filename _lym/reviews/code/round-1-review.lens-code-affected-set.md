```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change, the callers, tests, docs and rules it reaches, and whether the diff leaves any of them wrong. One LOW finding.

**Per change, the set found:**

- **`scalarSetTag` keeps the leaf tag only when it decodes the value** (`internal/yamlengine/set.go:300`).
  - `SetValues` top-level leaf branch (`set.go:277`): covered; its doc (`set.go:112-114`) is updated.
  - `SetSparse` top-level leaf (`layers.go:294`): covered; its doc (`layers.go:171-173`) is updated.
  - `setShapedValue` (`set.go:513`) and `setEntryValue` (`set.go:912`) pass `!!null`. Their result is the same before and after: a `!!null` leaf still takes its own text's tag, and an empty value still keeps `!!null`. Covered, nothing to change.
  - `setPerNameEntryLeaf` (`set.go:610`) passes the template entry's tag, so the new fallback reaches it too. Its own doc ("a scalar under the tag a set over leaf takes", `set.go:593`) is still right. Three sentences describing the same path are not (see the finding).
  - Package doc, open-map shaped paths (`internal/yamlengine/doc.go:61`): `!!null` path, unchanged. Covered.
  - `TestSetSparse` has a new row and an updated doc line (`layers_test.go:108,134`). `TestSetValues` and the configengine tests don't assert an explicit `!!bool`/`!!int` tag or a "cannot decode … as a !!bool" message; the grep found none. Nothing left asserting the old behaviour.
  - Specs and docs: no spec under `_lym/specs` or `docs` describes how a `--set` tags a value. The `configcli` docs (`doc.go:64`) describe the post-write load check, which is unchanged. Covered.
  - PATTERN entries: `PATTERN-config-layers` doesn't apply, because no stored value changes meaning and no reinterpretation is needed (existing files are untouched). `PATTERN-config-key-names` doesn't apply either: no new message names a key. `PATTERN-test-speed`: the new rows sit in tests already gated by `tiergate.Require(t, 0)`. No declared PATTERN changes for this round. Covered.
- **The beam autonomy key now lands as plain text `unattended`.**
  - Readers: `dobbyengine.checkTaskSetting` (`config.go:223-232`) takes the string `unattended`. `LoadConfig` decodes into a `Config` with no autonomy field. `hubgeom.AutonomyWithRefusal` goes through `LookupAutonomy`. All agree with the new written form.
  - The `beamsetting` comment ("false and true are YAML booleans in a layer, and unattended is text", `beamsetting.go:71-72`) matches.
  - The template caveat about older builds (`template.yaml:7`) is still accurate. Covered.
- **`TestDispatchSet` takes a module per row** (`configcli_test.go`): only this test is affected; the other rows default to loom. Covered.
- **Commit messages:** `1789cdadc` carries a `Root-Cause:` trailer naming `scalarSetTag`'s tag choice, which is the defect the diff removes. `62edd7160` has no trailers and needs none. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and no check was loosened. Covered.

**Findings:**

1. LOW · consistency · `internal/yamlengine/set.go:152`
   Three doc sentences still say a per-name `P.&lt;name&gt;.&lt;rest&gt;` set is written "under the template entry's tag". `setPerNameEntryLeaf` now hands that tag to `scalarSetTag`, so a value the entry's tag cannot decode takes its own text's tag instead. The stale sentences are `set.go:152`, `layers.go:187` and `internal/yamlengine/doc.go:88`. The change description also says "The doc comments of `SetValues` and `SetSparse` state the new rule", which these sentences contradict.
   Evidence: `set.go:610` (the `scalarSetTag(leaf.Tag, pair.Value)` call) and `set.go:305` (the new decode condition).

**Tool calls:**
1. Grep for docs, tests and specs describing the set-tag rule: my context didn't hold the docs and specs outside the diffed files.
2. Read `internal/yamlengine/doc.go:30-90` and grepped the configengine/configcli docs: the package doc wasn't in my context.
3. Grep for tests asserting "cannot decode … as a !!bool/int": to find tests that pinned the old explicit-tag refusal.
4. Grep for specs, help text and the template caveat: to check docs outside `internal` and the beam template's comment.
5. Grep for the "under the template entry's tag" sentences and PATTERN mentions of `--set`: to place the stale sentences exactly.
