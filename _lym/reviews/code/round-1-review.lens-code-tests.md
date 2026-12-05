```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for the test that would fail if it broke.

**Critical behaviours and the test that pins each**

- **One grant per segment, refused a second time, and carried into a new generation:** pinned by `TestRecordHardCapGrant` (`internal/shedadapters/circling_test.go`), with rows for the second grant, a round that is not escalated, a decided round, and the `CarryRecords` round-trip.
- **The Bouncer's `atHardCap` reads the grant, so a continue at the cap runs another round:** pinned by `TestBouncer_Escalation_RecordedDecision`, in its row for a grant at the hard cap.
- **The circling verb's cap check reads the grant:** pinned by `TestCirclingVerb_Refusals` ("continue at the hard cap raised by the segment's grant", which expects cap 5) and `TestCirclingVerb_Records` (the extra-round row).
- **`--extra-round` is refused at halts and in a segment that already holds a grant:** pinned by two rows of `TestCirclingVerb_Refusals`.
- **`--in-scope` is admitted at any cause once the segment holds a grant, and refused without one:** pinned by `TestRecordInScopeContinue` and `TestRecordCircling`.
- **Eligibility reads the grant over the Bouncer's awaits-operator mark (open, granted here, and at the raised cap):** pinned by the three new rows of `TestEscalationEligible`.
- **`RuleBudget` reopens a spent continue only at the round the grant was recorded at:** pinned by two new `TestRuleBudget` rows. The existing row "spent continue closes only the continue at halts" (Round 0, GrantRound 0) pins the fix in commit 0151e3f.
- **Rulings are refused where the settlement table does not give them, and a relaunch keeps the same note slug:** pinned by `TestSeam_JudgeRulings`.
- **The verdict's `rulings` key: refused on a hand-on, and refused without a finding or a call:** pinned by `TestReadArbiterVerdict`.
- **The driver's awaits-operator fact (`loomArbiterSeam.AwaitsOperator`) reads the grant:** no test. `TestLoomArbiterSeam_AwaitsOperator` (`internal/loomcli/drivewiring_test.go:147`) holds no grant or open-extra-round row.
- **Hub events record actor `arbiter` and class `lym-settle` (`SettleEventDraft`, `SettlementEventDraft`):** no test.
- **Each ruling note gets its own slug from round and finding id, so a later round never overwrites an earlier note:** no test. The tests check only that the slug stays the same.
- **The driver files every note an outcome carries:** pinned only for a single note (`internal/sheddriver/drive_test.go:631`, `:640`). No row files two or more notes.

**Findings**

1. **MEDIUM**, class `design`, at `internal/loomengine/arbiter.go:52-73`.
   - Summary: no test pins `SettleEventDraft` or `SettlementEventDraft`. Two breaks would go unnoticed: an arbiter call recorded under the strand's own name or with no `lym-settle` class, and a non-arbiter call given the class. Either mis-attributes calls in the event record, which the added entry "every call a cold agent takes names that agent in the event record" asks to be correct.
   - Evidence: grep finds `ClassLymSettle` in no `_test.go` outside `internal/dobbyengine/reportflush_test.go:150`, and finds neither draft function in any test.
   - Fix: add one table test in `internal/loomengine`, with rows for an arbiter strand, a plain strand, an arbiter restep and an arbiter spawn record.

2. **MEDIUM**, class `design`, at `internal/shedarbiter/rulings.go:104` (`RulingNotes`).
   - Summary: nothing checks that two rulings with different finding ids or rounds get different slugs. If the round or the finding id dropped out of the hash key, a later ruling would overwrite an earlier ruling's board note, and that note would be lost.
   - Evidence: `internal/shedarbiter/call_test.go:1452-1456` asserts only that the slug stays the same across a second `Judge`.
   - Fix: in `TestSeam_JudgeRulings`, add a second ruling (D2) to one row and assert that the two slugs differ. Optionally also check a different round.

3. **LOW**, class `design`, at `internal/loomcli/drivewiring.go:173`.
   - Summary: the driver's awaits-operator fact now goes through `arbiterstop.AwaitsOperator`, but `TestLoomArbiterSeam_AwaitsOperator` has no row with an open extra round or a grant at this round. If this line went back to `facts.AwaitsOperator`, every capped round at full would go straight to the operator, the extra round would never open, and no test would fail.
   - Evidence: `internal/loomcli/drivewiring_test.go:154-155` has only the marked and decided rows.
   - Fix: add a row with autonomy full, the mark set, an open BLOCKING finding and no grant, expecting false.

4. **LOW**, class `design`, at `internal/sheddriver/drive.go:838-843`.
   - Summary: the note loop is tested with one note only. If the driver filed only the first note, for example only the deferred note, every ruling note after it would be dropped silently.
   - Evidence: `internal/sheddriver/drive_test.go:160`, `:631` and `:640` each carry one note.
   - Fix: change the `withNote` row in `TestGoDriver_Settle` to carry two notes and keep the `wantFiledNotes` order check.

5. **LOW**, class `consistency`, at `internal/loomcli/circling_test.go:310-311`.
   - Summary: the two new `TestRecordCircling` rows go through `recordCircling`, which only passes its arguments to `RecordInScopeContinue`. They duplicate `TestRecordInScopeContinue` in `internal/shedadapters/circling_test.go`: "AnotherCauseInASegmentHoldingAGrantIsAdmitted" (new) and "AnotherCauseIsRefused" (existing).
   - Evidence: `internal/loomcli/circling.go:378-384` and `internal/shedadapters/circling_test.go:367-368`.
   - Fix: keep the grant and no-grant pair in one test. The acceptance criterion asks for a circling verb test, so keep the `loomcli` rows and drop the new `shedadapters` row "AnotherCauseInASegmentHoldingAGrantIsAdmitted"; the existing "AnotherCauseIsRefused" row stays.

Tool calls:
1. grep for tests of the event drafts, the awaits-operator seam, grant users, the driver's note filing and the board-note filer. My context showed the diff's tests but not which existing tests reference these symbols.

Throwaway repositories created: none.
