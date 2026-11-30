# Card 10 — head-answer-rule

**Create:**
- `plan:internal/fabriccore#HeadAnswerKept` -> `func HeadAnswerKept(keptHead, keptSHA, head, sha string) bool`
- `plan:internal/fabriccore_test#TestHeadAnswerKept` -> `func TestHeadAnswerKept(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#HeadContains`

**Uses:**
- `internal/fabricengine/doc.go`

**Intent:** Move the one rule of the warp forwarding's fabric side into `internal/fabriccore` (Delivers "warpforward's fabric side").
After card 2, `warpforward.go` holds only thin delegations to `gitrepo` and `HeadContains`; the delegations decide nothing, and `HeadContains`' reuse of a kept answer is the rule.

`HeadAnswerKept` reports whether a kept answer still holds: the kept HEAD equals the current HEAD and the kept SHA equals the one asked for.
`HeadContains` asks it in place of its inline comparison, keeping its cache, its unborn-HEAD branch and its reads exactly as today.

`TestHeadAnswerKept` (tier0, parallel) has rows: same head and SHA keep; a moved head does not; another SHA does not.
It adds about 0.01 seconds to a tier0 run.
`TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory` and `TestHeadContainsWalksAgainForAnotherShaOrAMovedHead` stay: they alone pin that no history walk runs while the rule holds.

**ImpactSummary:** one internal comparison of `HeadContains` moves to the core; its callers in `pairteardown`, `battencli` and `internal/stencilsource` see no change.

**Commit:** 10: fabric: move HeadContains' kept-answer rule into the core
