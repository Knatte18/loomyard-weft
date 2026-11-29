---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/yamlengine/set.go#scalarSetTag
    summary: A fractional or exponent number set on an int key now lands under !!float and an int loader silently truncates it (beam max_runs=1.5 reads 1, -0.5 reads 0 and passes the negative check), where the explicit !!int tag used to make the write check refuse it; the change description's claim that a value no key takes is still refused is false for it.
    fix: "In scalarSetTag (internal/yamlengine/set.go), take the value's own resolved tag on a leaf not tagged !!null only when it resolves to !!str; for any other resolved tag keep leafTag, so the write check refuses it as before. Concretely, after the parse, replace `return parsed.Content[0].ShortTag()` with `tag := parsed.Content[0].ShortTag(); if leafTag != \"!!null\" && tag != \"!!str\" { return leafTag }; return tag`, keeping the `!!str` return of the failed-parse branch. Update the scalarSetTag, SetValues and SetSparse doc comments to say a value the leaf's tag cannot decode is written as text, and any other keeps the leaf's tag. Add a TestDispatchSet row on module beam setting max_runs=1.5 that expects the error to contain \"would not load after this write\", and a TestSetSparse row setting port=abc that wants \"port: abc\\n\". The exact marshalled form of `!!int 1.5` is unverified, so assert the refusal through TestDispatchSet rather than a TestSetSparse golden."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/yamlengine/set.go:276
    summary: On the SetValues path, which a standalone or seed-only base takes, the leaf tag comes from the existing file through applyExistingOverrides. So after autonomy=unattended lands as !!str, a later --set autonomy=true or false keeps !!str, is written as a quoted string, and checkTaskSetting refuses it; the refusal's way forward loops back to the same refusal.
    fix: "In SetValues (internal/yamlengine/set.go), collect the pristine template's leaves once (`pristineLeaves := make(map[string]*yaml.Node); collectLeafPaths(&pristine, pristineLeaves)`). In the plain-leaf branch, compute the tag from the template's own tag: `leafTag := leaf.Tag; if p, ok := pristineLeaves[pair.Key]; ok { leafTag = p.Tag }; if tag := scalarSetTag(leafTag, pair.Value); tag != leaf.Tag { leaf.Tag, leaf.Style = tag, 0 }`. A leaf the pristine template lacks keeps using its own tag. Add a TestSetValues row with template listKeyTemplate, existing \"squash: unattended\\n\" and pair squash=false, with contains \"squash: false\" and notContains `\"false\"`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/yamlengine/set_test.go#TestSetValues
    summary: SetValues' changed branch, where a value the leaf tag cannot decode takes its own tag and the leaf's style is reset, has no row; every TestSetValues tag-change row is a null case, so breaking that branch fails no test.
    fix: "Add a TestSetValues row with template listKeyTemplate (which holds `squash: true`) and pair squash=unattended, with contains \"squash: unattended\" and notContains \"!!bool\"."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/yamlengine/set.go#scalarSetTag
    summary: YAML 1.1 boolean spellings (y, yes, on, off, n, no and their case variants) on a !!bool leaf used to be refused under the explicit tag. They are now written as text, and yaml.v3 decodes that text into a typed Go bool as true or false, so they land where they were refused before.
    fix: "Choose one. Accept the change, since a typed bool loader takes these spellings with their YAML 1.1 meaning, and drop the change description's claim that a value no key takes is still refused. Or, in scalarSetTag, keep leafTag on a !!bool leaf for each of yaml.v3's YAML 1.1 bool spellings, so the write check refuses them as before, and add a TestDispatchSet row expecting the refusal."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/yamlengine/set.go:152
    summary: Three doc sentences still say a per-name P.<name>.<rest> set is written under the template entry's tag. setPerNameEntryLeaf now passes that tag through scalarSetTag, so a value the entry's tag cannot decode takes another tag.
    fix: "Reword the clause at internal/yamlengine/set.go:152, internal/yamlengine/layers.go:187 and internal/yamlengine/doc.go:88 to say the key is written under the tag a set over the template entry's leaf takes, or as a flow list, matching setPerNameEntryLeaf's own doc at set.go:593."
---

### [BLOCKING] A float on an int key lands and is silently truncated

**Location:** `internal/yamlengine/set.go#scalarSetTag`

**Issue:** `decodesUnderTag("!!int", "1.5")` fails, so the fallback parses `1.5` and returns `!!float`.
The file then holds `max_runs: 1.5`.
yaml.v3 decodes a float64 into an `int` field through `int64(resolved)` (`gopkg.in/yaml.v3@v3.0.1/decode.go:641-645`), so `dobbyengine.LoadConfig` reads `MaxRuns` (`internal/dobbyengine/config.go:102`) as 1.
`-0.5` reads as 0, which passes the negative check.
Before the diff, the kept `!!int` tag made the value unloadable, so the write check refused it.
The same widening reaches every int key of every module on both write paths, and the per-name entry leaves through `setPerNameEntryLeaf`.
This is focus entry 3's question, settled: one write path now lets through a value the key does not take, and the loader misreads it.
The change description's design decision ("a value no key takes is still refused") is true for `abc` but not for `1.5`.
The refusal row this fix adds also covers the lens's report that no test pins a mistyped value still being refused.

### [MEDIUM] On the SetValues path, a text level cannot be set back to a boolean

**Location:** `internal/yamlengine/set.go:276`

**Issue:** `applyExistingOverrides` (`internal/yamlengine/reconcile.go:399`) copies the existing file's tag onto the template leaf.
So once `autonomy: unattended` is stored as `!!str`, `scalarSetTag("!!str", "true")` keeps `!!str`, and the encoder quotes the value as `"true"`.
`checkTaskSetting` (`internal/dobbyengine/config.go:224-231`) takes only a YAML boolean or `unattended`, so the write check rolls the write back.
Its way forward names `--set autonomy=<false|true|unattended>`, which hits the same refusal.
`SetSparse` takes the tag from the template alone, so a hub worktree is not affected; a standalone base and a seed-only module's base are.
The diff makes this state reachable: before it, no `--set` could land text on a boolean leaf.

### [MEDIUM] SetValues' tag fallback has no test row

**Location:** `internal/yamlengine/set_test.go#TestSetValues`

**Issue:** The branch at `set.go:277-279` rewrites the leaf's tag and resets its style when the tag changes.
The diff now reaches that branch for a non-null leaf, and no `TestSetValues` row drives it: the existing tag-change rows set or replace nulls.
`TestSetSparse`'s new row covers only the sparse path.

### [LOW] YAML 1.1 boolean spellings now land on typed bool keys

**Location:** `internal/yamlengine/set.go#scalarSetTag`

**Issue:** yaml.v3 resolves `yes` as a string, so `!!bool yes` failed to decode before the diff and the write was refused.
Now it is written as text, and `decoder.scalar` turns the strings `y`, `yes`, `on`, `n`, `no`, `off` and their case variants into a Go bool (`decode.go:677-689`).
For `beam.autonomy` the per-task check still refuses `yes`; a key decoded into a `bool` field takes it.
Whether to keep refusing these spellings is a choice the code cannot settle alone.

### [LOW] The per-name entry-leaf docs still claim the template entry's tag

**Location:** `internal/yamlengine/set.go:152`

**Issue:** `setPerNameEntryLeaf` (`set.go:610`) passes the entry leaf's tag to `scalarSetTag`, so the new fallback applies there.
The sentences at `set.go:152`, `layers.go:187` and `doc.go:88` still describe the key as written under the template entry's tag.
The change description says the `SetValues` and `SetSparse` doc comments state the new rule, and these sentences contradict it.

## Rejected

- code-tests, MEDIUM, no `TestDispatchSet` row pinning that a mistyped value is still refused: merged into F1, whose fix adds that refusal row.
- code-tests, LOW, no `TestSetSparse` row for a numeric leaf that cannot decode its value: merged into F1, whose fix adds the `port=abc` row.
- code-tests, LOW, no row for the per-name entry-leaf path with a value its tag cannot decode: the tag choice is `scalarSetTag`'s alone, and `setPerNameEntryLeaf` passes the leaf tag through unchanged. The `TestSetSparse` leaf rows pin the rule, so a row per caller duplicates them.