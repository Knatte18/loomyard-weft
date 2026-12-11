---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/configcli/preset.go:39
    summary: New Go and doc text names the config key all_targets bare, against PATTERN-config-key-names, which asks for the full <module>.<dotted path>
    fix: "In internal/configcli/preset.go, presetCommand's Long text, replace \"Afterwards set what the preset cannot know, such as a tier's all_targets.\" with wording that names no key, such as \"Afterwards set what the preset cannot know, such as the directories a tier's whole run tests.\" A full key name would have to be rendered through configengine.KeyName, and gateslot's tier key constants are unexported. In docs/languages.md, in the section The preset, replace \"such as a tier's `all_targets`\" with \"such as `gate.tiers.<tier>.all_targets`\"."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/configcli/preset.go:112
    summary: A module whose commit landed but whose push failed is reported as uncommitted, left out of written and not refreshed, and stops the preset, so a hub whose push keeps failing never gets its later modules written
    fix: "In applyPreset, after writeHubWide returns, treat a result whose writeErr is nil and whose commitErr satisfies errors.As(result.commitErr, &pushFailed) with pushFailed of type *fabricengine.PushFailedError (exported in internal/fabricengine/pushclassified.go; newHubCommit in hubwide.go returns bolt.Push's error only after CommitWritten succeeded) as written: append the module to written and go on to the next module. Collect each such push failure into a \"notice\" field of the success envelope saying the module was committed and its push is owed to the next board sync. Keep stopping on a writeErr or on any other commitErr. Update the doc.go Presets paragraph to say a failed push does not stop the verb. Add a TestApplyPreset row whose fake commit returns a *fabricengine.PushFailedError, expecting code 0, every module in written and the notice; that the row fails before the fix is unverified."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/langtable/languages.yaml:262
    summary: The goal lists the farm keys among what the operator copies by hand, but neither preset sets one; the reason in the hub docs holds, yet no ruling records this narrowing of the goal's list
    fix: Leave the code as it is and defer the finding to the run's parent. The parent either rules the farm keys out of the preset's scope, since docs/gate-farm.md makes `gate.farm.enabled` part of pairing and `gate.farm.toolchains` names other languages than the hub's own, or files the farm keys as a board note. Accepting the omission is recommended.
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/python-hub.md:6
    summary: The python guide's intro names gate.yaml, language.yaml and shuttle.yaml as the hub's side, and the next line says lym writes them through the preset, but the preset also writes lenses.yaml, which the typescript guide lists
    fix: "In docs/python-hub.md line 6, change \"The hub's side is its `gate.yaml`, `language.yaml` and `shuttle.yaml`.\" to \"The hub's side is its `gate.yaml`, `language.yaml`, `lenses.yaml` and `shuttle.yaml`.\", as docs/typescript-hub.md line 6 has it."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/langtable/preset.go#parsePresetSetting
    summary: A top-level quoted scalar such as a quoted null or 5 is passed on as its bare text and loses its quoting, while the same scalar inside a mapping or list keeps it; no shipped preset holds one
    fix: "In parsePresetSetting's yaml.ScalarNode case, refuse a scalar whose value.Style is yaml.DoubleQuotedStyle or yaml.SingleQuotedStyle, with a message such as \"its preset key <module>.<key> holds a quoted scalar, which a config set reads as its bare text; want it unquoted\". Add a row to TestParse_RefusesAMalformedTable for it. Both shipped presets hold only plain top-level scalars, so they still parse."
---

### [BLOCKING] all_targets named bare in the preset verb's help and in languages.md

**Location:** internal/configcli/preset.go:39, docs/languages.md (section The preset)

**Issue:** `PATTERN-config-key-names` asks that a config key named in a message, comment or doc be written in full, `<module>.<dotted path>`, and that Go text render it through `configengine`'s key-name helper.
The cobra Long text says "such as a tier's all_targets", and `docs/languages.md` says "such as a tier's `all_targets`".
The hub docs in the same diff write it in full, as `gate.tiers.tier0.all_targets`.
The fork also flagged the `PresetSetting.Key` doc comment's "such as tiers.tier0".
That comment describes the module-relative form the field holds, not a key named for a reader to set, so it is left out of this finding.

### [MEDIUM] A failed push stops the preset and misreports a committed module

**Location:** internal/configcli/preset.go:112

**Issue:** `newHubCommit` (hubwide.go:169-187) commits through `CommitWritten` and then returns `bolt.Push`'s error, a `*fabricengine.PushFailedError`.
`writeHubWide` records that as `commitErr`, and `hubWrite.failure` words it as "edited <path> but it is uncommitted".
`applyPreset` then stops, leaves the committed module out of `written`, and `runPreset` skips the board refresh for it.
On a hub whose push keeps failing, every rerun commits `gate` again and stops there, so `lenses`, `language` and `shuttle` are never written.
The same wording on a single `--set` predates this diff; the stop that blocks the later modules is new.

### [MEDIUM] The farm keys are left out of the presets with no ruling

**Location:** internal/langtable/languages.yaml:262

**Issue:** The goal lists "the farm keys" among what the operator copies from docs/typescript-hub.md, and asks a preset to replace the copying.
Both presets set no farm key, and both hub docs state that "The preset sets no farm key, since a hub sends tier runs to a farm only once [the farm](#the-farm) is paired."
`docs/gate-farm.md` lines 20-21 make `lym config gate --set farm.enabled=true` part of pairing, so the reason holds.
The decision record's Scope, Decisions and Rulings are empty, so the narrowing is the writer's own call, and the parent rules on it.

### [LOW] The python guide's intro omits lenses.yaml

**Location:** docs/python-hub.md:6

**Issue:** The intro names `gate.yaml`, `language.yaml` and `shuttle.yaml` as the hub's side, and the changed next line says lym writes "them" through the preset.
The python preset also writes `lenses.lens_set: python`, which the new section names, but the intro does not list `lenses.yaml`.

### [LOW] A top-level quoted scalar loses its quoting

**Location:** internal/langtable/preset.go#parsePresetSetting

**Issue:** A scalar is passed on as `value.Value`, its bare text, so a preset author's `key: "null"` reaches `scalarSetTag` as `null` and is written as a null, and `"5"` on a shaped key becomes a number.
Inside a mapping or list, `toFlow` and `yaml.Marshal` keep the quoting, so the two positions read one spelling differently.
Both shipped presets hold only plain top-level scalars (`python`, `typescript`, `diff`, `false`), so nothing ships wrong today.

## Rejected

- code-scope F2 (only python and typescript hold a preset, against "a preset per language row"): the goal's phrase says where a preset lives, the row field is optional by design, and the summary gives the reason the go, dotnet and none rows have no setup that fits every hub.
- code-correctness F3 (a nested alias passes the parse and fails at write time): hypothetical, since no shipped preset holds an anchor, and `TestApplyPreset` writes every shipped preset, so one would fail there before release.

## Focus verdicts

- Farm keys: the omission is justified by `docs/gate-farm.md`'s pairing step, but it is not recorded; see F3.
- Presets against the hub docs: each key and value of both presets matches the guides' build, tier0 (`dir: .` for typescript only, as the guides give), inert paths, refuse_raw, the python skills, rename keys and `shuttle.deny_python`. `gate.gates.webster.scope: diff` is the one template gate key the guides change: the template has `webster` at scope `all`, and every other key matches. Each new "The preset" paragraph lists exactly the keys its preset writes. The python preset adds `lenses.lens_set`, which the python guide's body never set; see F4.
- Scalar quoting: see F5. Flow rendering holds for every value shape the presets use. `TestApplyPreset` pins the build and tier0 commands exactly, and every python module's write passed its loader, since the run reached four commits with exit 0.
- Commit failure path: `written` lists committed modules, and the refusal text names the uncommitted edit, which is accurate for a failed commit. It is wrong for a failed push; see F2.
- hubwide.go refactor: `setHubWide` and `editHubWide` give the same envelopes, error texts, `preserved` and notice fields, and layer-event recording as before. The preset path uses `writeHubWide`'s result through `failure()` only. Not a defect.
- Tests: `TestApplyPreset` checks the gate and lens values. The python `language` and `shuttle` values are checked only through their loader's acceptance, which the test economy rule leaves as no finding. A preset naming a module the registry lacks would panic in `TestApplyPreset` for both shipped rows. The parse refusal rows leave out the empty-name and alias cases, and a missing refusal row is no finding.
- Wording: see F1 and F4. The doc.go, the langtable comments and the research preamble and index entry otherwise follow the repository's conventions.
