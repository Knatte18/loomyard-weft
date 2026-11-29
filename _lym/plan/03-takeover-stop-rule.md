# Card 3 — takeover-stop-rule

**Create:**
- `plan:internal/fabriccore#TakeoverFacts` -> `type TakeoverFacts struct`
- `plan:internal/fabriccore#TakeoverVerdict` -> `type TakeoverVerdict string`
- `plan:internal/fabriccore#TakeoverNone` -> `const TakeoverNone TakeoverVerdict = "none"`
- `plan:internal/fabriccore#TakeoverReadEntry` -> `const TakeoverReadEntry TakeoverVerdict = "read_entry"`
- `plan:internal/fabriccore#TakeoverReadMark` -> `const TakeoverReadMark TakeoverVerdict = "read_mark"`
- `plan:internal/fabriccore#TakeoverHandedOver` -> `const TakeoverHandedOver TakeoverVerdict = "handed_over"`
- `plan:internal/fabriccore#TakeoverPending` -> `const TakeoverPending TakeoverVerdict = "pending"`
- `plan:internal/fabriccore#JudgeTakeover` -> `func JudgeTakeover(facts TakeoverFacts) TakeoverVerdict`
- `plan:internal/fabriccore#TakeoverSlugs` -> `func TakeoverSlugs(trailers []string, runSlug string) []string`
- `plan:internal/fabriccore_test#TestJudgeTakeover` -> `func TestJudgeTakeover(t *testing.T)`
- `plan:internal/fabriccore_test#TestTakeoverSlugs` -> `func TestTakeoverSlugs(t *testing.T)`

**Edit:**
- `internal/fabricengine#takeoverStop`
- `internal/fabricengine#primeTakeovers`
- `internal/fabricengine#primePushTakeovers`
- `internal/fabricengine#unpushedTransitionSlugs`
- `internal/fabricengine_test#TestRejectedRecordsPush_ReadsTheTakeover`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#ReadHandOverMark`
- `internal/fabricengine#retryWeftPush`

**Intent:** Move the judgement of a rejected records push that meets a takeover entry into `internal/fabriccore`'s new `takeover.go`; the engine keeps every read and every error type (D2, D3, D5).

`TakeoverFacts` holds the run's slug, this machine's `fabriclayout.MachineNames`, whether the entry was read and found and the entry as a `fabriclayout.TakeoverEntry`, and whether the hand-over mark was read and found and the mark.
`JudgeTakeover` answers in today's order, asking for each read only when the earlier facts leave the answer open, so no path reads more than today:
a zero machine set or an empty slug is `TakeoverNone`; an unread entry is `TakeoverReadEntry`; no entry, or one naming a machine the set holds (a former name included), is `TakeoverNone`;
an unread mark is `TakeoverReadMark`; a mark naming the entry's machine is `TakeoverHandedOver`; anything else is `TakeoverPending`.
`TakeoverSlugs` is the slug list a prime push reads: the non-empty trailer values of the commits origin lacks, oldest first and each once, then the named run when it is not among them.

`takeoverStop` and `primeTakeovers` loop on `JudgeTakeover`, doing the read each answer names and returning today's results: nil, the error wrapping `ErrHandedOver` with today's text, the `*TakeoverError`, the handed-over slug list and the pending list.
Until card 4, the engine copies the `shedengine.Takeover` that `ReadUpstreamTakeover` returns into the facts' entry.
`unpushedTransitionSlugs` reads each commit's trailer value as today and `primePushTakeovers` hands the values to `TakeoverSlugs`; the `ErrTakeoverPassOwed` wrapping stays in the engine.
`retryWeftPush`'s own call order is unchanged, so `isTakeoverStop` and the executor's class mapping see the same errors.

Tests, `internal/fabriccore`'s new `takeover_test.go`, tier0, about 0.05 seconds added to one tier0 run:
- `TestJudgeTakeover`: a row per verdict, among them a former name of this machine, a mark naming another machine than the entry's, a zero machine set and an empty slug.
- `TestTakeoverSlugs`: order and dedup, an empty trailer skipped, the named run appended when absent and not repeated when present.

`TestRejectedRecordsPush_ReadsTheTakeover` drops the rows these tables hold:
`EntryNamingAFormerNameOfThisMachineReplaysAndLandsBothSides` and `MarkNamingAnotherMachineThanTheEntrysDoesNotMatch` by `TestJudgeTakeover`;
`APushNamingATakenOverRunWithNoCommitOfItsOwnStillReadsItsTakeover` by `TestTakeoverSlugs` and the kept `APushNamingTheRunNotTakenOverStillReadsTheTakenOverRun`;
`HandedOverRunAtItsLandRowIsStillSetAside` by the kept `HandedOverRunsCommitsAreSetAsideAndTheOthersLand`, which sets aside the same run's commits whatever their row;
`APrimePushRejectedByAnotherRunsCommitWithNoEntryReplaysAndLands` by `TestJudgeTakeover`'s no-entry row and part 2's replay tests.
It keeps `ZeroMachineNamesLeavesTheTakeoverUnreadAndReplays`, the one test of `retryWeftPush`'s zero-names guard, which decides before any takeover read, and `ARunOriginEndedAndARunHandedOverAreBothSetAsideAndTheOthersLand`, the one row of the two set-aside sources in one replay.
The zero-names and empty-slug rows of `TestJudgeTakeover` pin `takeoverStop`'s own guard, which the core rule carries.
The change description lists the deleted rows, and for each kept row the rule it alone guards.

**ImpactSummary:** Four unexported engine helpers now ask the core; their signatures, errors and texts stay, so `retryWeftPush` and every caller of the push are unaffected.
