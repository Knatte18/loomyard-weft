# battencli, beamcli, boardengine and fabriccli tests on shared hubforge templates

`hubforge-batten-beam-board-fab` · Task · enhancement, batten, workspaces, board, fabric, docs

Decision record: [Sketch](decision-hubforge-batten-beam-board-fab.md)

Depends on: [`hubforge-onerepo-fabric-teardown`](design-hubforge-onerepo-fabric-teardown.md), [`autonomy-board-module`](design-autonomy-board-module.md)

Filed from the Sketch `hubforge-pair-templates`.

Takes: hubforge-onerepo-fabric-teardown landed: the one-repository mark on hubforge.Shape and its build branch, the shared-template moves of internal/fabricengine, internal/pairteardown and internal/landingshed, and the study's outcome naming them. This part builds the record's D6 parts 3 and 4 in that order, as one run: D6's 'part 3' and 'part 4' both mean this part, and the D6 and D7 criteria's 'each part's change description' means this part's one change description, naming both record parts' packages. D7's before and after runs name this part's packages together: lym gate test --tier 2 --host local --no-carry ./internal/battencli ./internal/beamcli ./internal/boardengine ./internal/fabriccli. D9 for this part is record part 4's final update: status: open, the template recommendation acted on in all seven packages by both part slugs with second clones still built per test, the battencli and fabriccli restructure named as left to batten-fabric-test-restructure, the item git-lookups-in-process wrote kept; the D9 criterion's 'after part 4' applies to this part. Code facts the record does not state: internal/battencli already declares registrations in hubtemplates_integration_test.go (taskHub) and beamguard_integration_test.go:27; its one-pair group of about 24 tests matches taskHub but for the slug. internal/beamcli declares none and builds every hub with CopyHub(Shape{Anchor: "."}) plus AddPair or AddPairWith; its beam pair 'b' with SkipPush and Beam (about 9 tests) and plain pair 'task1' (about 8 tests) match battencli's shapes, and each package declares its own registration under its own key. internal/boardengine adds pairs through addPublishedPair and newReconcileHub (originreconcile_integration_test.go) and addPushedPair (pushreplay_integration_test.go:68). internal/fabriccli adds pairs through addLandedPair (removelanding_integration_test.go:39) and direct AddPair or AddPairWith calls. None of the four packages has a builder cap.
Delivers: D1, D3, D4 and D5 for internal/battencli, internal/beamcli, internal/boardengine and internal/fabriccli: their tests on shared registrations kept in each package's own test files under D4's two-copy floor, every writing test on its own copy, the D3 second clones at anchor_integration_test.go:272, hubpull_integration_test.go:97 and boltreplay_integration_test.go:537 left per test. D7 for those four packages. D9 for record parts 3 and 4: the study's outcome and index entry in their final form as takes states.
Exports: No symbol: registrations and copy helpers stay in each package's own test files, called by that package's tests in this part.

The part changes these packages:

- internal/battencli (about 100 changed lines)
- internal/beamcli (about 100 changed lines)
- internal/boardengine (about 60 changed lines)
- internal/fabriccli (about 80 changed lines)
- docs/research (about 10 changed lines)
