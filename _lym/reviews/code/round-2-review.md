---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay
    summary: The goal's second Done-when item is still unmet. The tree under review (d8202fee2) gives internal/boardengine 4,799 tier1 git calls in `lym gate report`'s package_costs row, the same as ffe69b6d1, against the board entry's 5,382, a cut of about 11% where at least half is required. The round's fixes touched only assertions and docs, the decision record holds no ruling, and the package's other git-running tests are as they were.
    fix: "Bar: the tier1 git_calls of internal/boardengine in `lym gate report`'s package_costs row, now 4,799 (measured 2026-12-19T13:14:17 by the code-burler-fix gate call on HEAD d8202fee2), against the board's 5,382; the target is 2,691 or fewer. The parent ruled this in scope, so it is writer work: rewrite the package's remaining git-running tests as a few broad flows over shared or registered hubs, as 42172d7c2 did for internal/fabricengine, and re-measure with `lym gate report` until the tier1 row reads 2,691 or fewer. Candidates, read but not verified to reach the bar, with no per-test figure on this tree: TestPush_BoardReplay (pushreplay_integration_test.go:104), whose subtests docs/research/test-git-call-sources.md:170-176 names among the heaviest; TestReconcileOrigin_OwnedElsewhere's per-subtest hubs (originreconcile_integration_test.go:497 onward); the shared hub-scope hub of TestReconcileOrigin_EndedRuns, which could move into a registered template the way hubtemplates_integration_test.go's templates do; and the per-test fixtures of holdwrite_integration_test.go, ownerset_integration_test.go, endedset_integration_test.go, registrysetter_integration_test.go and statuspushed_integration_test.go. Every check a rewritten base test made must still be made by a flow test, or be named in _lym/landing/summary.md and a Loosened-Check trailer. Then update the measured figure in summary.md's `## Git processes measured` and in the boardengine clause of docs/research/test-git-call-sources.md's preamble and docs/research/README.md's index entry. Unverified: that the candidates together reach 2,691."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
    answer: Both the report's yaml `outcome` and the README index entry carry the boardengine-broad-flow-tests clause, status stays open, and the figure 4,799 still matches the tree under review.
  - id: F3
    status: resolved
    answer: The merged Bolt replay subtest asserts the KindRepoAdvanced mutation with Target filepath.Base(board) and Detail originHead, and the code-burler-fix gate call on d8202fee2 passed with it.
  - id: F4
    status: resolved
    answer: summary.md now gives 4,799 against 5,382 and the study-backed wording on per-test builds through production verbs, which docs/research/test-git-call-sources.md:88 bears out (2,753 of fixture 4,306).
  - id: F5
    status: resolved
    answer: The done-mark rows record the backoff delays and assert none, and the doc comment names it; the gate call on d8202fee2 passed.
---

### [BLOCKING] The package's git calls still fall by about 11%, not by half

**Location:** internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay

**Issue:** The board entry's Done-when asks that internal/boardengine's tier1 git calls, as `lym gate report` gives them, fall by at least half from 5,382.
The latest tier1 row, measured by the code-burler-fix gate call on HEAD d8202fee2, reads 4,799, the same figure ffe69b6d1 gave.
The decision record's `## Rulings` section is empty, so no ruling accepts 4,799, and the parent ruled the bar in scope.
This round's commits add assertions and update docs; they rewrite no further test, so the gap is unchanged.
Where tests were rewritten, each check the base made is still made or named: the repo_advanced mutation now sits in the Bolt replay subtest, the empty backoff of a reaching push in the done-mark rows, the render's files in the sync scenario's board-write step, and the dropped Raddle rows are named in summary.md and a Loosened-Check trailer.
The carried class is `design` rather than `decision`, because the prior-findings rules require a finding ruled in scope to be carried with a class other than `decision`.
That rule takes precedence over the format's rule for aggregates whose verified candidates fall short of the bar.
