The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/guards-refused-scoper-none/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/burlerengine.TestTemplate_FillsWithAllMarkers/fix_step/all_markers_supplied:
internal/burlerengine/template_test.go:161: stencil.FillWith() = stencil: unfilled top-level marker(s): design_handoff; want nil

github.com/Knatte18/loomyard/internal/burlerengine.TestTemplate_OptionalDirectives/fix_step_renders_an_empty_optional_marker_cleanly:
internal/burlerengine/template_test.go:264: stencil.FillWith() with friction_directive empty = stencil: unfilled top-level marker(s): design_handoff; want nil

github.com/Knatte18/loomyard/internal/shedadapters.TestRecordInScopeContinue/RulesADesignFindingTheFixerHandedToTheParentInScope:
internal/shedadapters/circling_test.go:338: InScopeFindings() = [D1 F1], <nil>; want [D1]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
