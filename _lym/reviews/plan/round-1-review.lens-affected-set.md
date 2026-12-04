```yaml
lens: affected-set
outcome: reported
```

**Affected-set lens: what each card's change forces outside the card, and whether a card covers it.**

## Per change: the set found, and the cards that cover it

1. **Level text `true`/`false` → `halts`/`off`, plus the deleted `AutonomyOn`/`LevelOn`/orchengine int level (card 1).**
   - Card 1's own regex finds 48 files under `internal`. Each test file among them has its hitting functions on card 1's or card 2's lists: stopclass, beamsetting, dobbyengine, orchengine, orchcli, beamcli, reedengine, hubgeom, arbiterstop, loomcli, shedarbiter, sheddriver, battencli, configcli, configreg, configsync, landingshed, boardcli, boardengine and hubreconcile.
     - The sheddriver functions in `lymsettle_test.go` and `stopidentity_test.go` are all listed.
     - `beamcli/dobbyintake_integration_test.go:95` is inside the listed `TestHubIntakeDeps_ReadsTheBoard`.
     - `loomcli/arbiter_test.go:74` is inside the listed `TestArbiterVerb_FilesTheDeferredNote`.
   - False hits: `catchup_test.go:96` ("ALevelOneIs") and `reedengine/bindings_test.go:125` ("AutonomyOnly").
   - Covered: cards 1 and 2.
2. **Old level names in prose, help and comments (D1).**
   - Covered:
     - Card 4: `contracts/specs/shed-recipe-spec.md`, the bouncer stencils and the arbiter stencil.
     - Card 7: `orch-role.md`, `role-autonomy.md`, `role-slack.md` and `docs/overview.md`.
     - Card 1: `template.yaml`.
   - `docs/research/*` are measurement reports and are exempt.
   - Missed:
     - `internal/slackcli/hook.go:81`, a CLI help string: "While the orch's autonomy is on, only a reply that opens with [operator] is posted."
     - `internal/slackcli/hook.go:163`, a comment.
     - `internal/dobbyengine/severe.go:10` (file header) and `:734`, both "autonomy is on".
   - Partly covered: cards 4 and 5.
3. **The bar words `autonomy-on` → `autonomy-halts` (card 1).**
   - `reedengine` members are covered.
   - The `internal/testkit/tmuxrec/testdata/session-*.json` recordings hold the old format string. No test compares them with reed's format, and they are stand-ins, so nothing breaks.
   - Covered: card 1.
4. **The hubgeom settings view's autonomy text (card 1) and two new `BeamMode` fields (card 6).**
   - The readers are the full `BeamMode` struct literals in `internal/hubgeom/beammodes_integration_test.go:130` and `:256`.
   - Card 1 lists both `TestBeamModes` and `TestBeamModes_AFailedReadCostsItsOwnValue`. Card 6 lists only `TestBeamModes` and `TestRenderToDisk_ReadsTheInstalledBeamModes`.
   - Partly covered: card 6.
5. **Triage memory and `NoteView` fields (card 8).**
   - Readers: `intake_test.go` (the listed tests, `bugNoteAt` and the `intakeHarness` methods), `events_test.go` `TestRecordEvents_DobbyActs` and `dobbyintake_integration_test.go` `TestHubIntakeDeps_ReadsTheBoard`.
   - Other hits are unrelated `Notes:` fields (raddle, sheddriver).
   - Covered: card 8.
6. **`autonomy: full` fixtures in the pawl and Slack seam tests.**
   - `loomcli/pawlwiring_integration_test.go:35` and `slackcli/wiring_test.go:77` write `full`. Card 1 doesn't rename `full`, so card 4's claim that they keep passing unchanged holds.
   - Covered: card 4.
7. **The profile-block and reinterpretation test values.**
   - `reinterpret_test.go:492` keeps `autonomy: true` under the `unattended` rename. Card 2 keeps such rows, asserting `ReinterpretAutonomyFull` alone.
   - Covered: card 2.

## Findings

- **LOW · consistency · `internal/slackcli/hook.go`**
  - Summary: the Slack hook's CLI help text (line 81) and comment (line 163) say "autonomy is on", and no card targets `hook.go`. D1 says every place that shows a level uses the new names, so after card 4 the help text names a level that no longer exists.
  - Evidence: `internal/slackcli/hook.go:81`, `internal/slackcli/hook.go:163`.
  - Fix: add `internal/slackcli/hook.go` to card 4's Edit list, rewording both to "while the orch's autonomy is halts or full".
- **LOW · consistency · `internal/dobbyengine/severe.go`**
  - Summary: card 5 edits members of `severe.go` and its `doc.go`, but the file header (line 10) and the doc at line 734 still say "autonomy is on" / "having autonomy on", which D1's names retire.
  - Evidence: `internal/dobbyengine/severe.go:10`, `internal/dobbyengine/severe.go:734`.
  - Fix: card 5 adds the file self glyph, or the enclosing member of line 734, and rewords both.
- **MEDIUM · design · `_lym/plan/06-triage-cadence-keys.md`**
  - Summary: card 6 adds `TriageCadence` and `TriageTypes` to `BeamMode`, but lists only `TestBeamModes` among hubgeom's view tests.
    - `beammodes_integration_test.go` holds a second full `BeamMode` literal at line 256, outside `TestBeamModes`'s span, in the test card 1 lists as `TestBeamModes_AFailedReadCostsItsOwnValue`.
    - If that test compares whole structs, it breaks on the two new cells.
  - Evidence: `internal/hubgeom/beammodes_integration_test.go:130` and `:256`.
  - Fix: add `internal/hubgeom_test#TestBeamModes_AFailedReadCostsItsOwnValue` to card 6's Edit list. I didn't read that test's comparison, so this needs a check.

## Tool calls
1. Ran card 1's search and a wider level-literal search over Go: to get the full set of readers beyond the manifest.
2. Read the hits and enclosing test functions in files outside card 1's apparent targets: to check whether card 1 lists them.
3. Read the pawl and Slack seam tests, the function at `dobbyintake_integration_test.go:95`, and a non-Go search for old level names: none of these was in context.
4. Read the tmuxrec recording hits, a test search for card 8's triage fields, and the stencils and specs naming levels: to cover the non-Go readers.
5. Mapped the triage-field hits to their test functions and checked whether the recordings are asserted against reed's format.
6. Ran a wider search for other level-text forms (view `"on"`, `level` JSON, `autonomy on`) and read `hook.go` lines 78–82: card 1's regex misses these forms.

I created no throwaway repository.
