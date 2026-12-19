```yaml
lens: coverage
outcome: reported
```

Coverage lens report on the test-cut-shed plan. It checks every decision and criterion of the decision record against the cards and the tests they plan.

**MEDIUM — D4, shedengine `tier1` (card 15 and the Shared Decision "shared hubs in shedengine's tier1 tests").** D4 says the three takeover tests D5 keeps run "over one shared real hub". The plan rereads that as one hub per kept test, so it builds three hubs plus a fourth for `TestReplayFinalizeCheck`. That changes the answer key's operand with no `Added after Discussion` entry behind it. Either fold the three tests' rows onto one hub, or ask the parent to record the change.
- Evidence: decision record D4, shedengine bullet. Card 15 Intent: "each build one hub with `newTakeoverHub`".

**MEDIUM — D2, the shedadapters family "settle, clear and re-entry branch" and the "judge verdict mapping".** Card 35 moves only `Bouncer.settledEntry` and the tail of `Bouncer.judgeCall`. Four decisions get neither a move nor a judgement in "rules judged without a move":
- The verdict switch in `Bouncer.settle` (CONVERGED to Done, CONTINUE/CIRCLING to `settleUnconverged`), at `internal/shedadapters/bouncer.go:1252-1280`.
- `unearnedCircling`'s CIRCLING-to-CONTINUE narrowing, at `internal/shedadapters/bouncer.go:1290-1302`.
- The re-entry decision `reenterUnchanged`.
- The `settledGeneration` / `standsAsRecorded` choice.

No card carries these decisions, and no kept test is named for them once the cut card deletes the tests the report lists. Evidence: glyphs `internal/shedadapters#Bouncer.settle`, `#Bouncer.unearnedCircling`, `#Bouncer.reenterUnchanged`, `#Bouncer.settledGeneration`; card 35 Edit list.

**MEDIUM — D4/D2, loomshed red-first exit-code cases (card 28).** D4 moves "the per-label verdict, record and exit-code cases" to `tier0` rows. `TestDecideRedFirstRun` covers only passed/skipped/dirty/unjudged/other. Two kinds of case in today's table have no planned row, and card 30 deletes that test whole:
- Hold against terminal failure per exit code: exits 3, 4 and 5, decided by `holdsForCommitOrRecord`.
- The timed-out and crashed runs, which fail terminally instead of holding.

`holdsForCommitOrRecord` is already pure; it needs rows (exit 3, exit 4, exit 5, timed out, unjudged, runner crash), in `TestDecideRedFirstRun` or a table of its own.
- Evidence: `internal/loomshed/redfirstgate_test.go:78-223` (rows with `exit 3/4/5`, `timeoutLog`, `crashLog`); card 28 row list; card 30 Delete `internal/loomshed#TestRedFirstGate_VerdictPerLabelRecordAndExitCode`.

**MEDIUM — D5 / criterion D2 "plus a row for each deleted case that broke before or guards a record or run state" (cut cards 5, 9, 16, 23, 31, 38).** Each cut card deletes "a case past its rule's branch rows" with no exception. D5 keeps such a case as a row when it broke before or guards a record or run state. The criterion requires that row, and no card plans it. The same goes for D5's past-finding rule, "unless its case broke before and no kept test catches its break, in which case it becomes a row". The cut cards only say "a past finding no kept test needs", which drops the conversion to a row. The redundancy re-run catches a lost block, but not a lost run-state case whose blocks another test also covers.
- Evidence: decision record D5 Deleted bullets 4 and 6; acceptance criterion D2; card 5 Intent "and a case past its rule's branch rows" (same wording in cards 9, 16, 23, 31, 38).

**MEDIUM — D4 sheddriver / carry-over risk `godriver-settle-effect-and-nil-group-tests` (card 4).** Card 4 lists the rows `TestGoDriver_Settle` "keeps or adds", and says rows decided by the pure rules leave the table. It never says the remaining effect rows stay. Those rows cover:
- consume, guard refusal and tamper (`drive_test.go:342-349, 545`)
- wait context ended, stale wait record, and an orch goto during the wait (383-393)
- tackler-to-arbiter handoffs (452-517)
- notify, watched and commit lists (567-613)
- arbiter notes (664-695)
- restart with an open attempt (697-729)
- the newer-board-copy hand-over (772-849)
- recheck (862-872)
- start check (928-964)

None is decided by `decideDrive`, `repairCount`, `lastRestepAt` or `wakeRestarts`. If card 5 then deletes them by the report, these run-state and hand-back effects lose their only test. Card 4 should state that every effect row stays, or name the row that now holds each one.
- Evidence: sheddriver explorer map, case list of `internal/sheddriver#TestGoDriver_Settle`; card 4 Intent.

**MEDIUM — D2 sheddriver, `lastRestepAt` rows (card 3).** D2 says the last-re-step cases become rows "of the existing pure function that decides it… `sheddriver.lastRestepAt`". Card 3 puts them in `TestWakeRestarts` instead. That test derives `wakeRestarts`' input by calling `lastRestepAt`, so it asserts only the composed boolean, never the time `lastRestepAt` returns. Take the "newest counted record wins" row: if `lastRestepAt` picked the older record, `wakeRestarts` could still return the expected boolean, and the row would pass. Assert `lastRestepAt`'s returned time and found flag in those rows.
- Evidence: card 3 Intent, the `TestWakeRestarts` paragraph; decision record D2, sheddriver bullet.

**MEDIUM — D4 shedadapters Bouncer flow against the moved decision rules (cards 34 and 37).** Criterion D2 requires that "the flows of D4 pass over" each moved function. `TestBouncer_Flow`'s two rounds (CONVERGED to clear, and a soft-cap CONTINUE with a design-wrong key escalated and accepted) never set `EscalateDecisions`. So `decideDecisionRoute` and `decideDecisionAccept` are called only from their tables, and their caller wiring stays unproven. Either add a decision-escalation round to the flow, or name the kept test that drives `routeDecisions` (`TestBouncer_DecisionEscalation`).
- Evidence: `internal/shedadapters/bouncerdecision.go:181` (`if !b.cfg.EscalateDecisions`); card 37 Intent.

**LOW — D2 shedverbs "refusal and transient mapping" (card 18).** `TestStepRefusal` rows cover only the locked, busy and producer kinds. The transient-class and refusal-kind fields come from `fail` reading `shedengine.TransientOf` / `RefusalOf`, and are asserted only through `TestVerbsFlow`'s producer-error row. Card 18 doesn't judge whether the pre-step refusals belong to the family: `refuseArbiterAttempt`, `refuseUnarmedLoop`, the invalid loop id, and the nil `BuildShed` bootstrap. A line under "rules judged without a move" would settle it.
- Evidence: `internal/shedverbs/step.go:385-431`; card 18 row list.

**LOW — Shared Decision "rigs of external test packages".** It says "D5 forbids adding an export". D5 only deletes exports nothing reads after the cut; it forbids nothing. The rationale cites the wrong rule, though the outcome (helpers stay put) is admissible under D3's bound.
- Evidence: decision record D5 Deleted bullet 5.

Further tool calls (1): I grepped `internal/loomshed/raddlefile_test.go` / `raddlecheck_test.go` for their package clauses, the `newRaddleFileFixture` declaration, and the red-first test's exit and finding rows. My context had only an explorer's claim about the raddle files' package, and none of the red-first table's row bodies.
