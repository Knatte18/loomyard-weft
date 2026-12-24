```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff's changes force outside the lines it touches (lens `code-affected-set`).

**Affected sets**

1. **The rust row's preset gains a `language` module with `skills`** (`internal/langtable/languages.yaml:414-415`)
   - **Writer:** `applyPreset` in `internal/configcli/preset.go` loops over whatever modules the row holds and names no module, so it needs no edit. Covered.
   - **Verb help:** the `Long` text in `preset.go` lists modules after "such as". It leaves out skills for every language and is still true. Covered.
   - **`doc.go`:** the Presets section of `internal/configcli/doc.go` names no per-language contents. Covered.
   - **Parser:** `internal/langtable/preset.go` renders a list as one flow node. The TypeScript and Python rows already use the same shape. Covered.
   - **Readers of `language.skills`:** they take the list from config and have no branch on Rust. Covered.
   - **`RenameScribeSkills`:** it rewrites only `-comments` and `-build` names, so the two new names pass through it unchanged. Covered.
   - **Tests:** `TestApplyPreset`'s rust case is updated for the case name, commit count, written list and skills. The search for `.Preset` and `"rust"` in the Go code found no other test that pins the shipped rust preset. Covered.
   - **Shipped skills:** both names exist in the installed scribe 1.1.0. Covered.

2. **`docs/rust-hub.md` text** (lines 6, 15 and 163-170)
   - **Same doc:** the hub's file list, the preset's key list and the skills section all agree with the row. No old "no Rust skills" text is left. Covered.
   - **`docs/languages.md`:** the preset section and step 7 of "Adding a language" name no module contents. Covered.
   - **`docs/overview.md`:** its preset lines use "such as", and its Rust mentions are about the scoper only. Covered.
   - **`README.md` and `docs/gate-farm.md`:** they only link to the guide. Covered.
   - **`docs/research/harness-gap-survey.md` and its index entry:** they say a Rust preset landed and list no missing Rust skills as a finding. This change acts on none of the report's findings, so no preamble update is due. Covered.

3. **Rule documents**
   - **`PATTERN-language-table`:** the choice stays in the row, with no new kind. Covered.
   - **`PATTERN-config-layers`:** no key is added, moved or given a new meaning, so no reinterpretation is due. Covered.
   - **Declared PATTERN changes:** the directive declares none.
   - **Stencils:** none is changed, and the search found none that describes the Rust preset.

4. **Commit message** (`ebc10db8e`)
   - It matches the diff and carries no trailer or measured claim, and there is no departure from the answer key to explain. Covered.

**Findings:** none.

**Tool calls**
1. One combined search: skill mentions in the harness-gap survey, its index entry, Go uses of `.Preset` and `"rust"`, and files pairing Rust with skills or presets. My context held only the survey's preamble and no full list of tests that name the rust row.
2. Whole-word Rust mentions in `docs/overview.md`, and rust-row mentions in the `configcli` and `langtable` Go files. The first search listed `overview.md` as a match without showing the lines.

No throwaway repository was created.
