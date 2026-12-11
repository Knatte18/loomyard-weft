```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the goal points of the board entry.

**Decisions.** The goal of the decision record has no `Added after Discussion` entries.
- G1: a preset per language row, so each row can carry its own preset.
- G2: the preset is applied on request.
- G3: the preset replaces the hand copying that `docs/typescript-hub.md` asks for: the scoper, the build command, a whole tier0 block, inert paths, refuse_raw, the farm keys and `lenses.lens_set`.

**Changes and what they trace to**
- C1. `internal/langtable` gets the preset type, `parsePreset`/`parsePresetSetting`/`toFlow`, the `Row.Preset` and `rowFile.Preset` fields, the doc.go line and the parse tests. Traces to G1.
- C2. `languages.yaml` gets the `typescript` preset. Traces to G1 and G3. It covers everything G3 lists except the farm keys.
- C3. `languages.yaml` gets the `python` preset, including `language.*` and `shuttle.deny_python`. Traces to G1, since the goal asks for a preset per row. Its keys come from `docs/python-hub.md`, as G3 does for TypeScript.
- C4. `internal/configcli/preset.go` adds the `lym config preset &lt;language&gt;` verb and registers it in `configcli.go`. Traces to G2.
- C5. `hubwide.go` splits `setHubWide` into `writeHubWide`, `hubWrite` and `reportHubWrite`. This is forced by C4, which reuses the write and commit without the per-module envelope.
- C6. `preset_test.go` (`TestApplyPreset`) is forced by C2–C4.
- C7. `internal/configcli/doc.go` gets a "Presets" section. Forced by C4.
- C8. The docs `languages.md` (the preset section and step 7), `overview.md`, and the "The preset" sections and intro lines of `python-hub.md` and `typescript-hub.md` are forced by C1–C4, because the docs' old wording "lym writes none of them" became stale.
- C9. The preamble of `docs/research/typescript-hub-trial.md` and its `README.md` index entry are forced by C2 and C4, under PATTERN-research-preamble: the change acts on the study's finding.

**Decisions and the changes that build them**
- G1: C1, C2 and C3. The go, dotnet and none rows hold no preset; see F2.
- G2: C4, with C5 forced by it.
- G3: built by C2, except for the farm keys, which no change builds; see F1.

No change traces to no decision, so there is no unrequested scope.

**Findings**

F1
- severity: MEDIUM
- class: decision
- location: `internal/langtable/languages.yaml:262` (the `typescript` preset)
- summary: G3 lists "the farm keys" among what the operator copies by hand, but neither preset sets any farm key.
- details: The diff justifies the omission in three places:
  - `docs/typescript-hub.md:20`: "The preset sets no farm key, since a hub sends tier runs to a farm only once [the farm](#the-farm) is paired."
  - `docs/python-hub.md:22`, in the same words.
  - The design decisions in `_lym/landing/summary.md`.
- why it holds: `docs/gate-farm.md:20-21` makes `farm.enabled=true` part of pairing, so the reason holds technically. It is still a narrowing of the goal's list that no ruling records, and the `## Rulings` section of the decision record is empty.
- fix: leave the code as it is and defer to the run's parent to rule the farm keys out of the preset's scope. Recommend accepting the omission.

F2
- severity: LOW
- class: decision
- location: `internal/langtable/languages.yaml` (the go, dotnet and none rows)
- summary: G1 says "a preset per language row", but only the `python` and `typescript` rows hold one.
- why it holds: The summary gives the reason: a .NET or Go hub's tiers are its own, so no setup fits every hub of those rows. `docs/languages.md:101` also marks the preset as optional ("an optional `preset`").
- fix: no code change. The parent can confirm the reading that each row may hold a preset rather than must.

Tool calls: none, since the inherited context held the goal, the diff, the summary and the hub docs.
Throwaway repositories created: none.
