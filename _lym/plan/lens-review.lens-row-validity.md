```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. Checked whether each planned test row reaches its branch, fails when the code is wrong, and is needed.

**MEDIUM — Card 8, D8 upgrade criterion: no row writes a state record from before this change.**
- The broad test's harness starts from an empty state record (`internal/dobbyengine/intake_test.go:55-78`, `newIntakeHarness`). The row "filed before the upgrade's first tick is held" therefore runs the first-triage path, not the upgrade path.
- The upgrade path is a record that holds the old `stamp`, `full_since`, `full_left` and `last_tick.bug_notes` keys and must read as "no triage yet" through the new `since` key. No row reaches it.
- This guards a state record, and with it which notes the orch is told to release.
- Fix: add one step to `TestTriageStep_ListsCoveredNotesByCadenceAndLevel` that seeds the old-format record before the first tick. List the harness seeding on the card.

**MEDIUM — Card 8, D7 criterion "no other orch receives it": the tier-1 row cannot reach a beam's own-orch post as planned.**
- `TestHubIntakeDeps_ReadsTheBoard` builds `hubforge.CopyHub(t, hubforge.Shape{Anchor: "."})` (`internal/beamcli/dobbyintake_integration_test.go:35`). That hub holds no beam worktree.
- The row asserts that `hubTriageDeps`' Post "with no orch strand recorded for its worktree fails and posts nothing, while the prime's orch is recorded". With the prime as the only worktree, its worktree and the prime are the same, so the case contradicts itself.
- The dobbyengine broad test fakes `Post`, so it cannot show the absence of an ancestor walk either.
- Nothing names the beam the Shape needs or how the prime's orch strand gets recorded.
- Fix: name a Shape with a beam and the step that records the prime's orch, then assert the beam's post fails and the prime's orch gets no mail.

**LOW — Card 4, `TestRuleBudget`: the planned green-round rows at off, halts and full already exist.**
- `internal/arbiterstop/budget_test.go` already has these rows ("green round opens the accept at true / closes at false / closes at full").
- What is new is the closed text naming the verdict `none`. The table checks only `wantAccept`, `wantContinue` and `wantClosed` counts, so asserting that text needs a new field. The card does not name one.
- Fix: rename the three existing rows and add the text field, instead of adding rows.

**LOW — Card 5, `TestSevereHalts_StallChase`: the planned "halts" row repeats an existing row.**
- `severeFake` defaults to `level: AutonomyOn` (`severe_test.go:58`). That becomes halts after card 1.
- Row "AHaltWithSettleOrchIsChasedOnceAfterTheIntervalAndNeverPostedUnderTrue" (severe_test.go, in `TestSevereHalts_StallChase`) already chases without posting at that level.
- Fix: rename that row to read halts and drop the new one.

**LOW — Card 7, `TestOverviewAutonomyTable_MatchesTheRenderer`: the "a changed cell fails" step checks nothing.**
- It edits a copy of the block and asserts the copy differs from `AutonomyTable()`. That holds for any edit, whatever the production code does.
- The first equality already fails on a drifted cell.
- Fix: drop the mutation step, or point it at a shared compare helper the test would otherwise not exercise.

**LOW — Card 6, `TestLookupTriage`: overlaps the rows card 6 adds to `TestLookupTaskSettings`.**
- Both cover the template values and an entry's `run_settings` overriding the cadence.
- Only the parsing of the types (`bug, enhancement,` read as two types) is new.
- Fix: keep `TestLookupTriage` to the parse row and the struct fill, and drop the template and override rows from one of the two tests.

**LOW — Card 1, `ReadState` normalisation through `ReadStampedLevel`: no row reaches it.**
- `TestReadStampedLevel` tests the reader alone.
- A `ReadState` over a record stamped `"true"` reading as `halts` goes unasserted, and card 8's broad test does not plan it either.
- Fix: fold it into the old-record step of the first finding.

Tool calls:
1. Grep for the named tests and the `severeFake` struct: their tiers and the fake's level field were not in context.
2. Read `TestHubIntakeDeps_ReadsTheBoard`, `TestAutonomySettingLookup` and `circlingFake`: their fixtures and fake shape were not in context.
3. Read `TestRuleBudget`'s rows, `TestSevereHalts_StallChase`'s row names and `TestEnsure_StaleWalk`'s fixture lines: these were not in context.
