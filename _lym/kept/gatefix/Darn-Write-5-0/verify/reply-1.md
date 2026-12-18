Fixed all three failures, in one commit. Both were tests lagging behind the change that added the `to-parent` disposition; no product code changed.

- `TestTemplate_FillsWithAllMarkers/fix_step/all_markers_supplied` and `TestTemplate_OptionalDirectives/fix_step_renders_an_empty_optional_marker_cleanly`:
  `internal/burlerengine/template_test.go` now supplies `design_handoff` and lists it as optional, so the empty-value loop covers it too.
- `TestRecordInScopeContinue/RulesADesignFindingTheFixerHandedToTheParentInScope`:
  `internal/shedadapters/circling_test.go` expected `[D1]` for every successful row.
  It now expects the ids the row rules in scope, `[D1 F1]` for this one.

`lym gate test --gate darn-write` reported no failure, and `lym loom lint-comments` passed.
