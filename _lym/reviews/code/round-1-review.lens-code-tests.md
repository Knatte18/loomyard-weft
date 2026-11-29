```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that would fail if the behaviour broke.

**Behaviour → pinning test**
- dag groups cards that share a package or a file ahead of a nearer unrelated card → `TestDAGBatchifier_GroupsCardsThatShareCode` rows 1 and 2.
- dag lets unrelated cards share a batch when they fit → `GroupsCardsThatShareCode` row "cards with nothing in common share one batch when it fits".
- dag keeps plan order inside a batch → `GroupsCardsThatShareCode` row "cards inside a batch keep plan order…".
- dag dependency rules (uses a target, targets a use, shared target, dependant joins its dependency's batch) → `TestDAGBatchifier_KeepsDependenciesInOrder`, all four rows.
- dag keeps cover pairs (delete, rename) and C# re-sign pairs apart → `TestDAGBatchifier_SeparatesCoveringCards`.
- dag `MaxCards`, `Budget`, a lone card over budget, and position pricing → `TestDAGBatchifier_BoundsBatches`.
- dag returns every card once, with its profile, estimate and breakdown → `TestDAGBatchifier_ReturnsEveryCardOnceWithItsEstimate`.
- dag, after skipping a candidate as `tooLarge`, still lets a later fitting card join the same batch → **none**. In every row the skipped card is the last one that could join, so changing `continue` to `break` at `dag.go:106-108` passes all rows.
- dag returns an error when a card's estimate fails (`SizeSource` error) → none (LOW).
- The `dag` profile in the batcher template, and the dag kind's validation → `TestNamed` rows `templateDagProfileResolvesByName` and `dagProfileMissingBudgetErrors`, plus `TestLoadProfiles` `templateBuildsItsProfiles`.
- The cost profile still validates the same after `costParamsFromProfile` was extracted → the existing cost rows in `config_test.go`.
- The `boundary.go` `conflictsWithEarlier` refactor → existing `cost_test` boundary rows, and the dag `SeparatesCoveringCards` rows.
- The weaver template ladder and `batch_profile: dag` → `TestLoadConfig`, `TestResolveLadder` and `TestWire_BatchProfileFaults` `UnknownWeaverProfileFailsPreflight`.
- `DecisionTexts` spans, added-entry and malformed endings, fenced heading, repeat, no section, missing record → `TestDecisionTexts`.
- `DecisionTexts` with an empty `recordPath` returns nil → none (NIT).
- Report `reads` round-trip, and refusal of an entry with no path or no holds → `TestReport_JournalAndReadsAreOptional` and `TestParseReport_RefusesAReadsEntryLackingAField`.
- `JournalEntry` rendering → `TestJournalEntry`.
- `endAttempt` writes `JournalEntry(*report)`, so the `Reads:` list reaches `journal.md` → **none**. No run, record or re-entry test scripts a report with `Reads` and reads the journal file back. `record.go:121` could revert to `report.Journal` and every test would pass.
- Prompt carries each card's text, its Card Index entry and the one combined card gate, with no `--main-packages` and no `--gate batch` → `TestRenderBatchPrompt` `FirstAttemptNamesTheBatchAndCarriesItsCards`.
- Prompt carries the journal, Shared Decisions, Rename mechanic, used cards, cited decisions and added entries, and drops uncited decisions and unrelated cards → `CarriesTheSliceOfThePlanAndRecordsItsCardsNeed`.
- A missing journal or decision record renders `none` → `FirstAttemptNamesTheBatchAndCarriesItsCards`.
- An existing but blank journal renders `none` → none (NIT).
- `citedDecisions` dedups an id and keeps first-cited order across cards, and skips an id the record lacks → **none**. Only one card cites one id, D2. Removing the `!cited[id]` guard, or emitting in map order, fails no row (LOW).
- `usedCardEntries` excludes a card that is in the batch → **none**. `batchTestCards` cards carry no `Targets`, so dropping the `inBatch` skip fails no row (LOW).
- A gate config without the `card` key refuses → `GateConfigWithoutCardListRefuses` and the run_test `GateConfigWithoutAKeyRefusesNamingTheWayForward`.
- The batch attempt has one `batch` gate entry over all its cards → run_test `gateNames(i) == [batch drift]`, plus the prompt holds `--gate card --card 1-one --card 2-two`.
- The re-entry check runs one gate call → `reentry_test` `verify calls == 2`.
- `resumeAttempt`'s gate spec through the new `batchGateSpec` signature → the compile only. No resume test asserts the probed spec's gate names (LOW; the signature change is mechanical).
- The shuttleparity weaver attempt still builds after the `Plan` field was added and `LastBatch` removed → `producers_test` `buildWeaverAttempt`.

**Findings**

1. **MEDIUM** (design) — `internal/weaverengine/record.go:121`. Nothing tests that the journal file gets the report's `Reads:` list. That list is how the entry's "the next batch reads those spans directly" reaches later batches. Evidence: `run_test.go:288-372` and `reentry_test.go:25` only ever script `Journal: "tried"` and check the heading. `TestJournalEntry` (`journal_test.go:147`) tests the renderer alone. Fix: add a `Reads` entry to a scripted report in the existing journaled run_test row, and assert the `Reads:` bullet appears in `journal.md`.
2. **LOW** (design) — `internal/batcher/dag.go:106-108`. Nothing tests the skip-and-continue path, where a card over budget is marked `tooLarge` and a later fitting card still joins. Evidence: in `dag_test.go:629-828` every row's over-budget candidate is the last joinable one. Fix: add a row to `TestDAGBatchifier_BoundsBatches` where card 2 (40 lines) would overflow and card 3 (20 lines) still joins card 1, so batches are `{1,3},{2}` under budget 60 with no shared package.
3. **LOW** (design) — `internal/weaverengine/render.go:390-395`. Nothing tests that `citedDecisions` dedups an id, keeps first-cited order across cards, or skips an unknown id. Evidence: in `render_test.go:446-447` only card 2 cites, and only D2. Fix: in `CarriesTheSliceOfThePlanAndRecordsItsCardsNeed`, have card 1 cite D2 and a missing D7, and card 2 cite D2, then D1; assert D2 appears once, before D1.
4. **LOW** (design) — `internal/weaverengine/render.go:364-366`. Nothing tests that `usedCardEntries` excludes in-batch cards. Evidence: `batchTestCards` in `render_test.go:446-447` set no `Targets`. Fix: give card 1 `Targets: internal/y2.go`, have card 2 use it, and deny `1 — one — add the parser` under "The cards your cards use".
5. **NIT** (design) — `internal/weaverengine/render.go:410-412` and `internal/discussionparser/decisionids.go:125`. Two small `none`/nil paths are untested: a blank existing journal rendering `none`, and an empty `recordPath` in `DecisionTexts` returning nil. Evidence: `render_test.go:486-505` and `validate_test.go:672-723` have no such rows. Fix: add a blank-journal row, and an empty-path assertion beside `MissingRecord`.
6. **LOW** (design) — `internal/batcher/dag.go:316-319`. Nothing tests that a `SizeSource` error is wrapped with the card number. Evidence: the `dagSizes` fake in `dag_test.go:554` never errors. Fix: add a fake whose `Lines` errors, and assert `Batch` returns an error naming `card N`.

Tool calls:
- Grepped `run_test.go`, `reentry_test.go` and the resume and record tests for journal and Reads assertions: my context held the diff's test hunks but not the untouched run-level test rows.
