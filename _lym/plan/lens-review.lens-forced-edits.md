```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens: what each card's change forces outside the members it names.

**1. MEDIUM, card 15 (D8): two kept tests' `//testtiming:keep` reasons will name tests card 15 deletes.**
- `internal/planparser/parse_test.go:805` sits on `internal/planparser_test#TestParsePlan_GoldenFixture` and names `TestValidate_CardNumbering`.
- `internal/planparser/handle_test.go:118` sits on `internal/planparser#TestHandleIndexes` and names `TestValidate_HandleConsistency`.
- Card 15 deletes both named tests, says `TestParsePlan_GoldenFixture` "is not changed", and lists neither marker's test. This breaks the "Review: D8" criterion.
- Fix: add both test glyphs under Edit and reword their keep reasons to name `TestValidate_Findings`.

**2. MEDIUM, card 25 (D8): a kept test's keep reason will name two tests card 25 deletes.**
- `internal/loomengine/discussion_test.go:49` sits on `internal/loomengine#TestProducerSpecs_SkillsAndParentDirective` and names `TestDiscussionTable` and `TestPlanTable`. Card 25 deletes both.
- Fix: list that test under Edit and name `TestSeatTables` in its reason.

**3. MEDIUM, card 25 (D8): card 25 covers only part of what `cmd/lym#pathRules` names.**
- `cmd/lym/pathrules_test.go:58` names "the subpath-anchored PlanTable case". Line 61 names a second case: "The worktree-root subtest of `TestPlanTable`".
- Card 25 keeps only the subpath-anchored case as a row and renames only that reference. It says nothing of the worktree-root subtest, so that row could be dropped and line 61 left naming a deleted test.
- Fix: state that both cases stay as rows and both comments name `TestSeatTables`.

**4. MEDIUM, card 6: the folded notice steps set environment variables, and the card does not say how the host flow handles that.**
- The header at `internal/loomcli/notifystamp_integration_test.go:1-4` says the pusher guard runs "over the same hub, since that test too sets environment variables". The notice steps call `t.Setenv`, which panics in a test or subtest that calls `t.Parallel`.
- Card 6 runs these steps inside `internal/loomcli#TestWiring_SeamsReadConfigAndRecordsOverAPairHub`. It does not say whether that flow and its steps stay unparallel, or how the env settings are undone for the steps after.
- It also leaves the two step files' header comments (`notifystamp_integration_test.go:1-4`, `prreview_mail_integration_test.go`), which describe stand-alone tests, without an update.

**5. LOW, card 11: `delta.go`'s file header will go false.**
- `internal/planglyph/delta.go:1-4` says Delta is "the one place its error needs to be folded into ErrQuarryUnavailable". After card 11 the fold lives in `gitquery.go`'s `gitQueryError`.
- The header lies outside `internal/planglyph#Delta`'s span, and the Intent names no update for it.
- Fix: say in the Intent that the header is reworded. It cannot be added as a file target beside the member: that would be `redundant-file-target`.

**6. LOW, card 14: the narrower overview setup weakens `TestSetApproved`, which the card does not admit.**
- `internal/planparser_test#richOverview` (`approve_test.go:16-18`) builds an overview with a `root:` key, a framing paragraph and a `## Shared Decisions` body, so `TestSetApproved` checks the flip leaves all of that byte-identical.
- Folding it into `minimalOverview` drops that content, so the preservation check covers less. Card 14 still claims "every check of those tests still holds".
- Fix: build the case with `goodPlanVariant` over the golden overview, which holds a `## Shared Decisions` section.

**7. LOW, card 6: the ImpactSummary claims the builder call sites drop by two, and they do not.**
- `scankit.RequireFixtureBuilderCap` counts direct `hubforge`/`gitkit` call sites per file. A call through `copyHubTemplate` counts once, inside its helper.
- Removing two `copyHubTemplate(t, pairHubRegistration)` callers leaves the count unchanged.
- Card 9 recounts anyway, so only the claim is wrong.

Tool calls:
1. Grep of planparser keep reasons naming tests that cards 15–16 delete, every caller of `newDeltaFixtureRepo` and the per-language copiers, package clauses of the files that receive Create handles, and the pair-hub flow's steps. The pre-read lacked the marker texts, the caller set and the package clauses.
2. The text of the keep markers in the six packages that name tests, and outside mentions of the deleted loomengine tests. The pre-read gave only the marker locations.
3. A repository grep for every test, helper and file the cards delete, outside dated reports. I needed to find D8 references the pre-read might have missed.
4. Grep of `planglyph/doc.go`, `burlerengine/doc.go` and the callers of `concludeReview`/`concludeFix`, plus the `wiringPairHub` source. The pre-read lacked what the doc files say about the moved rules.
5. Two `lym quarry resolve` calls for the cards' existing glyphs and the Uses glyphs, plus a grep for keep markers in the tier1 files cards 6, 7 and 12 change. Every glyph resolved; I was checking glyph spellings.
6. The enclosing tests of the stale markers, the comments above `pathRules`, and the two flows' file headers. I needed the glyphs for findings 1–4.
