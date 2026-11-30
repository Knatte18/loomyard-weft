```yaml
lens: code-tests
outcome: reported
```

Behaviours and the tests that pin them:

1. An adopt hold takes a released task's start number away (`startOrder`'s `HoldOf` branch, `internal/boardengine/render.go:431`): no test.
2. The task behind a held task moves up and takes its number (`counted[parent]` is not raised for a held task): no test.
3. An adopt-fix hold's own fix task keeps its number (comes through `HoldOf`): no Queue-cell test. `TestHoldOf` (`internal/boardengine/registry_test.go:52`) pins only `HoldOf`'s answer, not that the start order uses it.
4. A held task, whether a dependency, an adopt hold or an open front task holds it, gets an empty Queue cell where it used to show `after &lt;handles&gt;` (`queueCell`, `render.go:846`): no test. No test at the review base asserted the `after` text either, so nothing was loosened.
5. Every board write passes the store's holds to the render (`board.go:217`, `replay.go:590`, `renderOwnerWrite` from `holdwrite.go`, `ownerset.go` and `registrysetter.go`): no test. A write that passed `nil` would go unnoticed.
6. The changed signatures of `Render`, `RenderToDisk` and `renderOwnerWrite`: the compiler pins them. Existing callers pass `nil` (`render_test.go`, `view_test.go`, `viewer_test.go`, `beammodes_test.go`, `boardtest/bench_test.go`). None of these exercises a non-nil holds argument.
7. The start order is now computed only in `renderFiles`, no longer in `newBoardView`, so the view projection no longer gets it: `TestRenderBoardData` (`view_test.go:91`) covers the projection. Its `Queue` field comes from `b.queue`, which the diff leaves alone, so this is covered as far as the projection goes.

Findings:

- severity: MEDIUM
  class: design
  location: `internal/boardengine/render.go:411` (`startOrder`) and `:846` (`queueCell`)
  summary: No test covers the behaviours the diff adds. An adopt-held task taking no number, the next task moving up, the adopt-fix task keeping its number, a held task's empty cell, and the board writes passing the store's holds would all survive being broken. The change description gives the Queue column being read only by people as its reason for adding no test. That exemption fits a layout or wording check of human-read output, but not the start-order logic that judges holds the way the dobby does. The rubric's Test economy bullet exempts only static prose. The fix is one table-driven test over `boardengine.Render` with a non-nil holds argument, asserting the Queue cell for each case against literal expected values.
  evidence: `_lym/landing/summary.md`, `## Tests` section ("The Queue column is read only by people, so no test pins its contents"). `grep` over `internal/boardengine/*_test.go` found no assertion on the Queue cell, `startOrder` or `queueCell`. Every `Render`/`RenderToDisk` call in the test diff passes `nil` holds (`001-internal-boardengine.diff`, lines 10–483; `002-internal-boardengine-boardtest.diff`, line 10).

Tool calls:
1. Searched the boardengine tests for Queue-cell, `startOrder` and `after` assertions, and the pattern backgrounds for a README or human-read test rule. The manifest's grep had not looked at those backgrounds.
2. Searched the repository's markdown for a rule that exempts human-read output from tests, and listed the tests the base commit `62f846495` touched. Neither was in the manifest.
