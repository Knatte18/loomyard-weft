```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines they touch.

**Per change, the set found and whether it is covered**

1. **`reportHubWrite` signature, and `setHubWide` split into `writeHubWide` + `hubWrite`.**
   - Callers are `setHubWide`, `editHubWide` and `applyPreset`, all updated.
   - No test calls `reportHubWrite`, `writeHubWide` or `hubWrite{}`.
   - Covered.
2. **New `lym config preset` subcommand (`configcli.go:799`).**
   - The bare-listing test at `configcli_test.go:270` asserts that `reconcile`, `menu` and the module names are listed. It does not need `preset`.
   - `buildConfigLong` lists no verbs explicitly.
   - `docs/overview.md` is updated at both sites; `doc.go` is updated.
   - `sandbox-howto.md:80` names only reconcile, which is unaffected.
   - Covered.
3. **`langtable.Row.Preset`, the `rowFile.Preset` key and the `parsePreset` shape.**
   - The parser's doc comment (`Parse`), `doc.go`, the `languages.yaml` header comment and `docs/languages.md` ("What a row holds", "The preset", step 7) are updated.
   - The `PATTERN-language-table` background needs no entry, because a preset is row data and no kind or registry is involved.
   - Covered, except for the config-key naming listed below.
4. **The python and typescript presets in `languages.yaml`, set against the hub guides.**
   - `typescript-hub.md`: intro line and new section updated, and both match the preset.
   - `python-hub.md`: intro line still says the hub's side is `gate.yaml`, `language.yaml` and `shuttle.yaml`. Its body never tells the operator to set `lenses.lens_set`, but the preset writes it.
   - `gate-farm.md:262-263` and `overview.md:1238` reference the guides and are unaffected.
   - Partly covered (finding 2).
5. **Wording added in docs and Go text that names config keys (`PATTERN-config-key-names`).**
   - Hub docs use full keys (`gate.tiers.tier0.all_targets`, `shuttle.deny_python`).
   - Three sites name a key bare: `preset.go`'s Long text, `docs/languages.md:102` and the doc comment on `langtable` `PresetSetting.Key`.
   - Not covered (finding 1).
6. **Research study acted on (`PATTERN-research-preamble`).**
   - The preamble outcome in `typescript-hub-trial.md` (status already `acted-on`) and the index entry in `docs/research/README.md` are both updated.
   - Covered.
7. **Commit messages and departures.**
   - The two commits carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and no loosened check appears.
   - Nothing is required.
   - Covered.
8. **Declared PATTERN changes.**
   - The directive declares none.
   - Nothing to land.

**Findings**

1. **BLOCKING · design**
   - Location: `internal/configcli/preset.go:39`, also `docs/languages.md:102` and `internal/langtable/preset.go:28`.
   - Summary: three new texts name a config key bare, which `PATTERN-config-key-names` forbids. The rule asks for the full `&lt;module&gt;.&lt;dotted path&gt;`, rendered in Go through `configengine`'s key-name helper.
   - The three sites:
     - The cobra Long text says "such as a tier's all_targets". It should be `gate.tiers.&lt;tier&gt;.all_targets` via `configengine.KeyName`, as `buildConfigLong` already does for `shuttle.deny_python`.
     - `docs/languages.md:102` says "a tier's `all_targets`".
     - The `PresetSetting.Key` doc comment says "such as tiers.tier0", where it should say `gate.tiers.tier0`.
   - Evidence: the `PATTERN.md:23` entry; `preset.go` diff line 39 ("Afterwards set what the preset cannot know, such as a tier's all_targets."); `languages.md:102`; `langtable/preset.go` diff line 28.
2. **LOW · consistency**
   - Location: `docs/python-hub.md:6`.
   - Summary: the intro line says "The hub's side is its `gate.yaml`, `language.yaml` and `shuttle.yaml`", and the edited line after it says lym writes "them" through the preset. The preset also writes `lenses.yaml` (`lens_set: python`), which the guide's body never tells the operator to set.
   - `typescript-hub.md:6` lists `lenses.yaml`, and the python guide should match it.
   - Evidence: `python-hub.md:6-7` and `:314-317`; the python preset `lenses: lens_set: python` in the `languages.yaml` diff; `typescript-hub.md:6`.

I created no throwaway repositories.

**Tool calls**

1. Grepped test callers of `reportHubWrite`/`writeHubWide` and the docs and tests that list config verbs, to check whether the changed signature and the new subcommand break any reader. My context had only the non-test grep.
2. Read the hub-setup mentions in `sandbox-howto.md`, the docs referencing the hub guides, and `configcli_test.go:255-280`, to check the readers of the guides and the verb-listing assertion.
3. Read the guide references in `overview.md` and `gate-farm.md`, and searched for "lym writes none" or "by hand" wording outside research, to find stale statements the new preset contradicts.
