```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds, the test row that would fail if it broke, or none.

**Per behaviour, the test that pins it**

- `CountAtRow` over hand-built records (halt entries with repeats, routed Stucks, entry-less stops, network waits, interrupted re-steps, pause, hand-over, arbiter resume and accept, handed-on review and budget escalations, wait by design, other rows, records with no identity, lym's re-steps): `TestCountAtRow` (`stopcount_test.go`).
- Entry-less failed stops get distinct identities and keys, the third is `operator` under `true` and `unattended`, and the facts land on the stop record and the notice: `TestGoDriver_RepeatedFailedHandBacks`.
- A stop that a dead driver left with the record closed opens a new identity and an `opened` settle record: `TestGoDriver_HaltCountCountsEarlierStops`, row 2.
- Earlier lym re-steps make the third stop severe: `TestGoDriver_HaltCountCountsEarlierStops`, row 1, but only over seeded records (finding 3).
- Takeover of an open identity at a blocked start, a new identity over a closed one, settle records stamped with id, class and index, and `RecordHalt` called with index and row: `TestGoDriver_RestartAtABlockedStop`.
- `RecordHaltFacts` writes the named entry, skips a stale index or another producer, and errors on a missing file: `TestRecordHaltFacts`.
- A fold clears `HaltFacts`: the assertion added to `TestAppendOrFold_Folds`.
- Settle record JSON fields `stop_id`, `class` and `history_index`: the new row in `TestParseSettleRecords`.
- `StopRecordFile`, `StopRecordLock` (lock outside the run dir) and `StopRecordRel`: `TestPathConstructors` rows.
- The stop record joins the commit pathspec in loom and batten: `TestStatusCommitPathspec` row and `TestBattenRunCommitPaths`.
- `classOf` for `owner-halt`, `pause`, `landing`, `bounce-budget`, `review-escalation`, `budget-escalation` and wait-by-design `""`: **none**. Only `unnamed` is reached through the driver (finding 1).
- `BudgetEscalation` in `loomArbiterSeam` and its read in `facts`: **none** (finding 2).
- Wait by design records no facts and carries no stamp: **none** (finding 1).
- `wakeRestartGap` does not restore lym's bound: **none** at the driver (finding 3).
- `handOver` takes `ensureTracked`, stamps its record and records the hand-back's facts: **none** through the driver (finding 4).
- The stamp is added to every notice (relay, question, the fallback line): only the one-notice case, through `checkHandBackStamp` (finding 5).
- Exact stamp and halt-key text: **none** against a literal (finding 5).
- `loadStops` on an unreadable record, `saveStops` failure, `RecordHalt` error and a nil `RecordHalt` or `Autonomy`: **none** (finding 6).
- The `Autonomy` and `RecordHalt` wiring closures in loomcli and battencli: **none** beyond the existing seam-filled checks.

**Findings**

1. **MEDIUM**, design (test gap). `internal/sheddriver/stopidentity.go`, `classOf`.
   Every driver-level test reaches only class `unnamed`: an error with no kind at `failed`, or a start refusal at `blocked`.
   No test drives an awaiting stop through the arbiter's hand-on and checks three things together: the hand-back settle record carries `review-escalation` or `budget-escalation` with the Awaiting entry's index, the count picks up that entry, and the facts are recorded.
   No test pins that a wait by design (awaiting, no escalation) records no facts and stamps nothing.
   None reaches `owner-halt`, `pause`, `landing` or `bounce-budget` either.
   Evidence: `stopidentity_test.go:59-72` (only `haltFailedStatus` and `haltBlockedStatus`), `:312` (the blocked start refusal); `classOf` in diff 003, lines 512-533.
2. **MEDIUM**, design (test gap). `internal/loomcli/drivewiring.go:156-162` and `internal/sheddriver/drive.go:886-892`.
   `BudgetEscalation` has no test: not the pending budget cause, not another cause, not a nil `PendingEscalation`, and not the error read as "no budget".
   Evidence: `drivewiring_test.go:101` tests `JudgesFirst` only.
3. **MEDIUM**, design (test gap). `stopcount_test.go:454-465` and `stopidentity_test.go:255-261`.
   lym's settles and "two earlier stops lym re-stepped" are pinned only over hand-built `go-rule` `restep` records with class `agent-failure`.
   The driver itself never writes such a record: `classOf` returns `""` for every `driveActionRestep`.
   So no test checks the count against records the driver writes.
   The D3 criterion "a wake past `wakeRestartGap` does not restore lym's bound" has no driver test with `CompletedWake` wired.
   The "an hour apart" row cannot fail on a wake, because `CountAtRow` reads no wake.
   Evidence: `stopidentity.go`, diff 003 line 515.
4. **LOW**, design (test gap). `drive.go:473-478`, `handOver`.
   No driver test covers the hand-over's identity, class and stamped record, or the facts and stamp on its hand-back.
   The `TestCountAtRow` hand-over row uses a hand-built blocked record with a history index, so it cannot show the class an entry-less hand-over gets.
   Evidence: `stopcount_test.go:394-399`.
5. **LOW**, consistency (tautological expected value). `stopidentity_test.go:182-189`, `:218`, `:326`.
   `checkHandBackStamp` rebuilds the expected stamp with the same `fmt.Sprintf` format as `haltStamp`.
   `wantFacts.Halt` comes from `shedrun.HaltKey`, the code under test, and no test pins `HaltKey`'s output against a literal.
   A changed stamp or key format passes.
   Also, the stamp is never asserted on a hand-back with more than one notice, such as a relay plus a question.
   Evidence: `stopidentity.go`, diff 003 lines 700-703; `stoprecord.go:188-190`.
6. **LOW**, design (test gap). `stopidentity.go`, `loadStops`, `saveStops` and `recordHalt`.
   Untested failure paths: an unreadable stop record read as fresh, a failed stop-record write, a `RecordHalt` error, a nil `RecordHalt` (facts on the stop record alone) and a nil `Autonomy` (level `false`).
   Evidence: diff 003, lines 547-573 and 653-698.

**Tool calls**

- grep of the test files in sheddriver, loomcli, battencli and shedengine for the new symbols, outside the new test files: to find which existing tests cover `classOf`, `BudgetEscalation`, `wakeRestartGap`, `SettleOpened` and `HaltFacts`. My context held only the diff's own tests.
- grep for tests of `loomArbiterSeam`, `StopRecord` and `RecordHalt` wiring, awaiting stops in `stopidentity_test.go`, and `driveNotices` tests: to confirm that no wiring or notice-stamp tests exist outside the diff.
