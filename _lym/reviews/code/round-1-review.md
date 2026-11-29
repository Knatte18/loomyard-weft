---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/stopidentity.go#classOf
    summary: "A stop the driver hands over to a newer build is classed `unnamed`, so a failed-state stop handed over counts as an entry-less halt and is stamped as one, where D3 counts a hand-over to a newer build as a wait that counts nothing and D2 gives it the class `stale-build`."
    fix: "In `classOf` (internal/sheddriver/stopidentity.go), add `case decision.Action == driveActionHandOver: return stopclass.ClassStaleBuild` directly after the restep/network case. `settleStop` already calls `trackStop` with the hand-over decision before `handOver` runs, so `handOver`'s `ensureTracked` keeps that class. `countsAsHalt` already excludes `ClassStaleBuild`, so `CountAtRow` then adds nothing for an entry-less stop handed over, while a blocked stop's Stuck entry still counts once through the history. Add a driver test in internal/sheddriver/stopidentity_test.go (tier0): a failed stop of kind `producer` with a `HandOver` seam whose `BuildChanged` answers true. Assert three literals: the stop record's class is `stale-build`, the hand-over settle record carries that class with a nil history index, and a later `CountAtRow` over those records at the row returns 0 halts."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/stopidentity.go#haltEntryIndex
    summary: "`haltEntryIndex` names the last history entry for every blocked stop, but a precondition-unmet halt persists `blocked` with the history unchanged (internal/shedengine/run.go:624). That stop is counted zero times, and when the earlier entry sits at the same row its four facts land on an earlier verdict's entry, which D7 forbids."
    fix: "In `haltEntryIndex` (internal/sheddriver/stopidentity.go), return nil when `preconditionUnmet(stop)` holds (same package, internal/sheddriver/driverules.go; it reads both `Reason` and the status-built `Error`). Every other `StateBlocked` persist in internal/shedengine (run.go:420, run.go:435, reroute.go:72) appends its entry first. Such a stop then counts once through its identity, since `classOf` gives it `unnamed`, and its facts stay on the stop record alone. Add a `TestCountAtRow` row, or a driver row in `TestGoDriver_RestartAtABlockedStop`, for a blocked status whose error opens with `shedengine.ReasonPreconditionUnmet` and whose last entry is an Awaiting entry at the same row. Expect 1 halt, no `RecordHalt` call, and the facts on the stop record."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/stopidentity.go#ensureTracked
    summary: "`ensureTracked` classifies with empty `driveFacts`, and `trackStop` overwrites the class the record holds. A restarted driver that hands back an awaiting review or budget escalation through `handBackFailure` (after a `resumeOpenAttempt` or `facts()` error) turns the class into the empty one, so the hand-back records and stamps no facts, carries no `settle:`, and its Awaiting entry is never counted."
    fix: "In `ensureTracked`, after the early return, call `d.loadStops()`. When `d.stops.Open && d.stops.Stop.StopKey == key` and the recorded class is `stopclass.ClassReviewEscalation` or `stopclass.ClassBudgetEscalation`, set `d.tracked, d.trackedKey = true, key` and return without calling `trackStop`. Those are the two classes `classOf` derives from facts that `ensureTracked` lacks. Every other recorded class is still classified afresh, so a class from a newer binary never reaches `stopclass.Settle`. Add a driver test: a record seeded open at an awaiting key with class `review-escalation` and an `OpenAttempts` that errors. Assert the hand-back settle record keeps class `review-escalation`, the stop record's facts carry `settle: orch`, and the notice carries the stamp."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go:336
    summary: "`closeStop` runs before every step. When the step refuses the arbiter's attempt and so runs nothing, the hand-back's `ensureTracked` opens a second identity at the unchanged stop key. An entry-less stop is then counted twice, and one stop gets two halt keys."
    fix: "Add a goDriver method in internal/sheddriver/stopidentity.go, for example `reopenStop(key StopKey)`. It sets `d.stops.Open = true` and saves the record when `d.stops.Stop.StopKey == key`, and sets `d.tracked, d.trackedKey = true, key`. Call it at drive.go:336, in the `attemptRefused` branch, before `handBackAs`, since a refused attempt leaves the run where it was. Leave the `Step`-error and parse-error paths opening a new identity, because the shed may have persisted a new stop before the envelope failed. Add a driver row with an arbiter attempt the step refuses at an entry-less failed stop, and assert that the record's `Opened` is unchanged and the count is 1."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/drive.go#battenHandBackNotice
    summary: "batten's hand-back notices drop D7's four stamps. At `Land` and `Worktree-Teardown`, `battenHandBackNotice` sends `RowStopNotice`'s own line and ignores the stamped one, so landing halts reach the orch with no `class:` or `settle:`. At other rows, `HandBackNotice` drops a second entry-less stop's notice, with its new `halt:` key, because its marker is keyed by history length (internal/battenshed/rownotice.go:150). The change description claims every notice carries the stamps."
    fix: "Carry the stamp to batten's notice path. Add an exported `HaltStamp string` field to `sheddriver.Stop` (internal/sheddriver/driverules.go), and in `handBack` (drive.go) set `stop.HaltStamp = h.Stamp` before `h.Stop = stop`. In `battenHandBackNotice`, append `stop.HaltStamp` to the row-stop line through a new trailing parameter of `battenshed.RowStopNotice`. Make `HandBackNotice`'s marker key the stop's halt key when the stamp holds one, and keep the history length otherwise. Unverified: that `handBackRun` hands `h.Stop` to `Notify`; I did not read `handBackRun`'s body, so the fixer confirms it before relying on the field. Add a battencli test for a Land stop whose notice ends with the stamp."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity_test.go
    summary: "No driver test reaches any class but `unnamed`. None pins an arbiter hand-on of an awaiting review or budget escalation (class and Awaiting index on the hand-back record, the count picking up the entry, the facts recorded). None pins that a wait by design records and stamps nothing, or covers the `owner-halt`, `pause`, `landing` and `bounce-budget` branches or a hand-over."
    fix: "Add a table-driven tier0 test in internal/sheddriver/stopidentity_test.go that drives `Run` through `driveHaltRun`-style fakes, one row per class branch of `classOf`. Rows: an awaiting stop with `EscalationPending` and an arbiter `Judge` that hands on (expect class `review-escalation`, history index len-1, halts 1); the same with `BudgetEscalation` true and `EscalationPending` false (expect `budget-escalation`); an awaiting stop with neither (expect no facts and no stamp); an ownership error (expect `owner-halt`, settle `operator` under `true`); a paused stop (expect `pause`); a landing `HandBack` blocked stop (expect `landing`); a bounce-budget blocked stop (expect `bounce-budget`). Write each expected value as a literal."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/drivewiring.go#loomArbiterSeam
    summary: "`ArbiterSeam.BudgetEscalation` and its read in `facts` have no test. Untested are a pending `budget` cause, another cause, a nil `PendingEscalation`, and an error read as no budget escalation."
    fix: "Add a tier0 table test in internal/loomcli beside the existing `JudgesFirst` test. Build `loomArbiterSeam` over a `shedarbiter.Deps` whose `Stop.PendingEscalation` returns, per row: (`shedadapters.EscalationBudget`, pending) → true; (`shedadapters.EscalationHardCap`, pending) → false; (`EscalationBudget`, not pending) → false; a nil `PendingEscalation` → false, nil. Assert each `(bool, error)` exactly. The F6 budget row covers the driver's error-as-false read."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity_test.go#TestGoDriver_HaltCountCountsEarlierStops
    summary: "The board entry asks that `wakeRestartGap` never restore a bound, and D3's criterion asks that a wake past it not restore lym's bound. No driver test wires `CompletedWake`, and the lym-settles count is pinned only over hand-built classed `go-rule` re-steps."
    fix: "Add a row to `TestGoDriver_HaltCountCountsEarlierStops`. Seed the two classed `go-rule` `restep` records as row 1 does, and wire `Deps.CompletedWake` (add a `completedWake` field to `haltRun` that `driveHaltRun` passes through) to return a stamp `driveTestEpoch.Add(time.Hour)` for `Build`. Expect `halts_at_row` 3 and `settle` `operator`, the same as without the wake."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/timingstops.go#matchChildRecords
    summary: "The new `opened` settle record is a stop's first record at its key, so the timing report's `matchChildRecords` can match it as the stop's settle record. `settlerOf` then no longer reports a stop lym re-stepped after a restart as settled by shed."
    fix: "In `matchChildRecords` (internal/reportengine/timingstops.go), skip every record whose `Action == shedrun.SettleOpened` in both candidate loops, before `namesStop`, since an `opened` record settles nothing. Add a row to that function's existing test where an `opened` record precedes a `go-rule` `restep` at the same key, and expect `SettledByShed`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity_test.go#checkHandBackStamp
    summary: "`checkHandBackStamp` rebuilds the expected stamp with `haltStamp`'s own format string, and every expected `Halt` comes from `shedrun.HaltKey`, the code under test, so a changed stamp or key format passes. No test pins either against a literal, or checks the stamp on a hand-back that sends more than one notice."
    fix: "In `TestGoDriver_RestartAtABlockedStop`'s open-identity row, assert the notice ends with the literal `; class: unnamed; settle: orch; halts_at_row: 1; halt: Build/2/blocked/seeded-1`, and set `wantFacts.Halt` to `Build/2/blocked/seeded-1`. Add a `driveNotices` row in internal/sheddriver/drivehandback_test.go with `Relay` and `Question` both set and a non-empty `Stamp`, and expect each notice to end with that literal."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity.go#recordHalt
    summary: "Five failure and unwired paths the diff adds have no test: an unreadable stop record, a failed stop-record write, a `RecordHalt` error, a nil `RecordHalt` (facts on the stop record alone) and a nil `Autonomy` (level `false`)."
    fix: "Add rows to the internal/sheddriver driver tests. A stop record file seeded with `not json` must not stop the driver. A `RecordHalt` that returns an error must still hand back with the facts on the stop record and the stamp on the notice. With `RecordHalt` nil and `Autonomy` nil at a blocked stop, expect the facts on the stop record and `settle: orch` at the third halt."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/stopidentity.go#classOf
    summary: "`classOf` checks `facts.EscalationPending` before `facts.BudgetEscalation`, so a budget escalation the arbiter admits is classed `review-escalation`. Today the arbiter refuses budget escalations (internal/arbiterstop/arbiterstop.go:75)."
    fix: "In `classOf`, move the `state == awaiting && facts.BudgetEscalation` case above the `facts.EscalationPending` case, so the cause decides the class whatever the arbiter's eligibility."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/stopidentity.go#loadStops
    summary: "An unreadable stop record is read as empty, so `openFoundStop` opens a second identity for a stop already recorded, and that stop counts twice when it left no history entry."
    fix: "In `loadStops`, on a read error, set a new goDriver field, such as `stopsUnreadable`. In `openFoundStop`, return early when it is set, as the no-path case does, since the driver cannot tell an unrecorded stop from a recorded one. Cover it with the F11 unreadable-record row by asserting no `opened` settle record."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names only `sheddriver`. The diff also changes the status file's history entries (`shedengine.HistoryEntry` gains four keys that `RecordHaltFacts` writes), the settle-record format and its new `opened` action (`shedrun`), a new committed stop record, loom's and batten's records commits, and batten's notices."
    fix: "In _lym/landing/summary.md under `## Merge danger`, rewrite **Blast radius** to name the run's status file history entries (`shedengine`), the settle records and the new `go-stop.json` stop record (`shedrun`), loom's and batten's records commits (`loomcli`, `battencli`), and the timing report's settle-record reader (`reportengine`)."
  - id: F15
    severity: NIT
    class: consistency
    origin: lens:code-scope
    location: internal/shedrun/stoprecord.go#HaltKey
    summary: "The board entry exports the halt key as the row's producer and the stop identity joined. `HaltKey` also joins the history length and the state."
    fix: "Make `HaltKey` return `key.CurrentProducer + \"/\" + id`, and update its doc comment and the `TestRecordHaltFacts` and `stopidentity_test.go` literals. Leave the first parameter as the stop key so callers stay unchanged."
---

### [BLOCKING] A hand-over to a newer build counts as a halt

**Location:** internal/sheddriver/stopidentity.go#classOf

**Issue:** `decideDrive` reaches the hand-over row (`driverules.go:287`) for a failed stop of kind `producer`, through `binaryEligible`.
`classOf` has no branch for `driveActionHandOver`.
Such a stop falls through to `stopclass.ClassUnnamed`, with a nil history index because the state is `failed`.
`CountAtRow` counts that identity as an entry-less halt (`stopcount.go:283`).
The hand-over's own `handBack` also stamps the notice `class: unnamed`, which reads `settle: operator` at the third count under autonomy.
D3 lists "a hand-over to a newer build" among the waits that count nothing, and the board entry asks the count to exclude exactly what D3 lists.
The `TestCountAtRow` hand-over row seeds a blocked record with a history index, so it never shows this case.

### [BLOCKING] A precondition-unmet halt points at an earlier verdict's entry

**Location:** internal/sheddriver/stopidentity.go#haltEntryIndex

**Issue:** `restoreUnderRunLock` (`internal/shedengine/run.go:621-627`) persists `StateBlocked` with `st.History` unchanged.
`haltEntryIndex` still returns `HistoryLength-1`.
When that entry is at another row, `RecordHaltFacts` silently skips it.
`CountAtRow` then counts the stop neither through the entry, which is no Stuck at the row, nor as entry-less, since the index is non-nil, so the stop counts zero.
When the entry is at the same row, for example the row's own earlier Awaiting entry, the four facts are written on that entry.
D7 says a halt that leaves no entry records its facts "never on the newest entry, which belongs to an earlier verdict".

### [MEDIUM] `ensureTracked` drops a recorded escalation class

**Location:** internal/sheddriver/stopidentity.go#ensureTracked

**Issue:** `classOf(stop, driveDecision{}, driveFacts{})` returns `""` for every awaiting stop, because `EscalationPending` and `BudgetEscalation` are false.
`trackStop`'s takeover branch (`stopidentity.go:582-586`) then overwrites a recorded `review-escalation` or `budget-escalation` class.
This happens at a restart where `resumeOpenAttempt` fails (`drive.go:294`), and wherever `facts()` fails (`drive.go:366`).
`recordHalt` returns no stamp for class `""`.
The hand-back to the orch then carries no `settle:`, though the board entry asks that every one read `settle: orch` or `settle: operator`.
`escalationHandedOn` also never counts the Awaiting entry.

### [MEDIUM] A refused arbiter attempt opens a second identity for one stop

**Location:** internal/sheddriver/drive.go:336

**Issue:** `run` calls `closeStop` before `Step`.
When the step refuses the arbiter attempt, it ran nothing, yet the hand-back's `ensureTracked` finds `tracked` false and the record closed, so `trackStop` opens a new identity at the unchanged key.
At an entry-less failed stop, which reaches the arbiter through a tackler escalation, `CountAtRow` counts the one stop twice.
D3 counts each stop once.

### [MEDIUM] batten's notices lose the four stamps

**Location:** internal/battencli/drive.go#battenHandBackNotice

**Issue:** The driver appends the stamp to `line`.
At `Land` and `Worktree-Teardown`, which hold the `landing` class, `battenHandBackNotice` sends `battenshed.RowStopNotice`'s own line instead (`drive.go:248`).
At every other row, `battenshed.HandBackNotice` sends nothing once its marker holds `handback <historyLen>` (`internal/battenshed/rownotice.go:150-152`).
A second failed stop with no history entry has the first one's history length, so its new key never reaches the orch.
The board entry asks every hand-back to carry the four facts on its notice.
The change description's line "Every notice of the hand-back ends with `; class: …`" is not borne out for batten.

### [MEDIUM] Driver tests reach only the `unnamed` class

**Location:** internal/sheddriver/stopidentity_test.go

**Issue:** The driver tests seed only `haltFailedStatus`, an error with no kind, and `haltBlockedStatus` with a start refusal.
Each class branch of `classOf` other than `unnamed` has no row that would fail if it broke.
The same holds for the escalation path that makes an Awaiting entry count, for the wait by design that must stamp nothing, and for the hand-over.

### [MEDIUM] `BudgetEscalation` is untested

**Location:** internal/loomcli/drivewiring.go#loomArbiterSeam

**Issue:** The seam's only consumer test covers `JudgesFirst`.
Breaking the cause comparison, or the nil `PendingEscalation` guard, fails no test.

### [MEDIUM] No driver test pins that a wake restores no bound

**Location:** internal/sheddriver/stopidentity_test.go#TestGoDriver_HaltCountCountsEarlierStops

**Issue:** The board entry delivers a count "so `wakeRestartGap` never restores a bound".
`CountAtRow` reads no wake, so the "an hour apart" row of `TestCountAtRow` cannot fail on one.
No driver test wires `CompletedWake` next to classed re-step records to show that the verdict holds after a wake.

### [LOW] The timing report matches the `opened` record as a stop's settle record

**Location:** internal/reportengine/timingstops.go#matchChildRecords

**Issue:** `openFoundStop` writes an `opened` record with settler `go-rule`, ahead of the stop's other records at the key.
`matchChildRecords` keeps the first candidate at the greatest history length, which is that `opened` record.
A note-only stop also takes the earliest record.
`settlerOf` reads neither a `go-rule` restep nor a tackler restep from it.

### [LOW] The stamp and key tests derive their expected values from the code

**Location:** internal/sheddriver/stopidentity_test.go#checkHandBackStamp

**Issue:** The expected stamp is built with `haltStamp`'s own format, and `wantFacts.Halt` with `shedrun.HaltKey`.
Both pass under any change to either format.

### [LOW] Failure paths of the stop record and the halt facts are untested

**Location:** internal/sheddriver/stopidentity.go#recordHalt

**Issue:** No test covers `loadStops`' unreadable-record branch, `saveStops`' failed write, a failing or nil `RecordHalt`, or a nil `Autonomy`.

### [LOW] An admitted budget escalation would be classed as a review escalation

**Location:** internal/sheddriver/stopidentity.go#classOf

**Issue:** The `EscalationPending` case comes first.
`EscalationPending` reports the arbiter's eligibility, not the cause, so the class depends on whether the arbiter admits budget escalations rather than on the cause.

### [LOW] An unreadable stop record double-counts a recorded stop

**Location:** internal/sheddriver/stopidentity.go#loadStops

**Issue:** After a read error the record reads as empty and closed.
`openFoundStop` then opens a new identity at a halted run, though the stop was recorded.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md

**Issue:** The door is called `one-way`, which suits a change that adds keys to persisted records.
The blast radius names `sheddriver` alone, while the diff changes formats and writers in `shedengine`, `shedrun`, `loomcli` and `battencli`, and the timing report reads the changed settle records.

### [NIT] The halt key joins more than the entry exports

**Location:** internal/shedrun/stoprecord.go#HaltKey

**Issue:** The entry's Exports read "the halt key, the row's producer and the stop identity joined".
`HaltKey` joins the producer, the history length, the state and the identity.
Readers treat the key as opaque, so nothing breaks today.

## Rejected

- The scope lens's case of a hand-back over an unreadable status, which sends no `settle:`: the driver knows no stop and no row then, so no class, count or key can be computed honestly. The other half of that finding is kept in F3.
- The idea that `CountAtRow` should already count lym's own `go-rule` re-steps from driver-written records: the current rule table has no lym retry row beyond the waits D3 excludes, and D4's retry rows are outside this entry. The missing proof against driver-shaped records is kept in F8 as a test gap.

## Focus verdicts

- The board entry's clauses: the diff builds every clause, but builds differently the exclusion of a hand-over (F1), the facts of a halt that leaves no entry (F2), `settle:` on every hand-back (F3, F5) and the halt key's shape (F15).
- `classOf` per action: every go-rule `restep` the current table writes, a network wait or an interrupted re-step, is classless and uncounted, as D3 asks. The tackler and arbiter resumes carry the class of the stop they settled. The hand-over is wrong (F1).
- Identity lifecycle: the main loop, `resumeOpenAttempt`, the arbiter and tackler resumes and the in-rule re-steps all close before stepping. A refused attempt reopens nothing (F4). The only steppers of a run are the drivers and the `step --until-stop` verb (internal/shedverbs/step.go:364). I did not establish whether any actor steps a halted run through that verb outside a driver, so I raised no takeover-sharing finding.
- `openFoundStop` and `ensureTracked` with empty facts: correct for a found failed, paused or blocked stop. Wrong for an awaiting escalation taken over (F3) and for an unreadable record (F13).
- `haltEntryIndex` and `CountAtRow`: each stop counts once, entry or identity, with the synthetic record deduplicated by `StopID`. The exceptions are a blocked stop with no new entry (F2), the double identity (F4) and the hand-over (F1).
- `handBack` and `recordHalt`: every route records facts before `Park` commits, and a later `RecordHaltFacts` write sits under the status lock. batten's notices lose the stamps (F5).
- Wiring: the paths, lock and commit pathspecs match in loom and batten. Loom reads the autonomy level by `location.WorktreeName`, batten by `slug`. `BudgetEscalation` is nil-safe in both.
- Tests: see F6, F7, F8, F10 and F11.
- Change description: see F5 and F14.
