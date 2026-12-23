---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go#resumeOpenAttempt
    summary: "A driver restarted while the fresh arbiter of a repeated halt is still running reads that attempt as closed, re-steps the row beside it, and answers the next halt at the same key with that attempt's verdict on the earlier halt."
    fix: "Decide open or closed per attempt from the attempt record's own spawn time, not from the settle records' newest spawn record. (1) In internal/sheddriver/arbitrate.go change `ArbiterSeam.AttemptEnvelope` to `func(attemptDir string) (envelopePath string, spawned time.Time, err error)` and update its comment; in internal/shedarbiter/seam.go return `attempt.EnvelopePath, attempt.SpawnedAt, err`; update the fake in internal/sheddriver/drive_test.go. (2) In `resumeOpenAttempt`, drop the `attemptClosed(records, key)` check. After `ReadTacklerAttempt` succeeds, take its EnvelopePath only when `!handedBackAfter(records, key, attempt.SpawnedAt)`. When envelopePath is still empty and arbiterDir is set, call `AttemptEnvelope` and take its path under the same test. When no attempt was open, return `Stop{}, false, nil` without the unreadable-envelope warning. (3) Delete `attemptClosed`, which has no other caller. (4) Extend the drive_test.go table with a row beside `an attempt a later hand-back closed steps first`: settle records hold a spawn and a later hand-back at awaitingKey, the arbiter attempt was spawned after that hand-back with no spawn record, and the driver must call the arbiter before any step. The fake needs a spawn time for this. drive.go may not grow past its ratchet entry of 1030 lines in cmd/lym/filelength_test.go; lower the entry if the file shrinks."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/loomcli/commitrecords.go#commitRecordsCmd
    summary: "A loom run with the llm driver writes no hand-back record when it parks, so `lym loom arbiter` still answers its next stop at the same key with the earlier attempt's verdict and question; the change description names this gap but the expected behaviour does not exempt it."
    fix: "In the `park != \"\"` branch of `commitRecordsCmd`, before `commitAndPark`, read the run's status, and when it is found and its state is neither running nor done, append `sheddriver.SettleRecord{StopKey: sheddriver.StopKeyOf(status), Settler: shedrun.SettlerParent, Action: shedrun.SettleHandBack, Outcome: \"the driver parked the run\", At: time.Now()}` through `sheddriver.AppendSettleRecord(shedrun.SettleRecords(c.location, c.runID), ...)`. A status that does not read or an append that fails is logged with a Warn and never stops the park. Do it in the command and not in `commitAndPark`: the Go driver's `loomPark` calls `commitAndPark` too, also at a hand-over, which must leave the attempt open. Name the record in the command's Long text and drop the last design-decision bullet, on a driver that writes no settle records, from _lym/landing/summary.md. The record has no StopID, HistoryIndex or Class; `haltHandedBack` and `CountAtRow` skip such a record. Unverified: how the stop-identity takeover in internal/sheddriver/stopidentity.go (near lines 180-210) reads a newest record with no StopID, which matters only for a run that changes from the llm to the go driver. Cover it by extending an existing commit-records or park test of internal/loomcli, not with a new top-level test."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go#reportFor
    summary: "On a failure hand-back whose stop has neither reason nor error, the new Reason clause reads empty or just `running`, and the real cause stands only in the report's rules."
    fix: "Add a field `Cause string` to `driveHandBack` in internal/sheddriver/drivehandback.go, documented as the failure that kept the driver from acting, empty when there was none. Set it to `cause.Error()` in `handBackStop` where it sets `h.Rules`. In `reportFor`, use `h.Cause` when both `stop.Reason` and `stop.Error` are empty, ahead of the paused text and the state, and name it in the comment. Do not write the cause into `stop.Error`, which the stop's classification reads. Keep drive.go within its 1030-line ratchet entry, together with F1's edits."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: internal/arbiterstop/holdreading.go#HoldReading
    summary: "Batten's notice hold still picks the newest arbiter attempt by stop key alone, so an applied attempt already handed to the parent ends the hold at once for a later stop that now gets a fresh arbiter."
    fix: "In `HoldReading`, treat an attempt already handed back as absent: after each `newestAttemptAt(attempts, key)` that finds one, in the awaiting branch and in the reading's attempt block, call `sheddriver.HandedBackSince(shedrun.SettleRecords(location, shedrun.SelfRunID), key, newest.SpawnedAt)`, return its error, and skip the attempt when it is true. Say so in the function's comment. The rows of holdreading_test.go that seed a hand-back at the key seed no attempt at that key, so they keep their results. Add one row to that table: an applied attempt at the key with a later hand-back reads `eligible`, with no attempt and a zero AppliedAt."
  - id: F5
    severity: LOW
    class: scope
    origin: handler
    location: internal/sheddriver/drivehandback_test.go#TestDriveHandBack
    summary: "No test checks that the run-stopped notice carries the stop's reason; the only assertion on that form matches just its opening words, so dropping the reason from it would pass."
    fix: "Add one row to the table of `TestDriveHandBack`: a `driveHandBack` with RunID run-1, no Question, Judged true and `Stop{OK: true, State: \"blocked\", LoopState: \"blocked\"}`, with orchRecorded true, wantSent 1 and wantParked true. Its wantReport holds `sent: Run run-1 stopped; stop report ` and `Reason: the review needs a decision. Answer briefly`. The table passes watched true, under which a judged blocked stop sends this form. The second string occurs only in the notice, since the report's own reason line ends without a period."
  - id: F6
    severity: LOW
    class: scope
    origin: handler
    location: internal/battencli/beamflow_integration_test.go#TestBeamFlow_ParentsVerbsAndNoticesFollowTheBeam
    summary: "Batten's wiring of the arbiter's Closed seam has no test, though an existing subtest already builds those dependencies; a wrong records path there would bring the stale question back for batten runs."
    fix: "In the subtest `MemberAgentsAreToldTheRunsParentOrch`, which already calls `c.loadedArbiterDeps()`, append a hand-back `sheddriver.SettleRecord` for a stop key to `shedrun.SettleRecords(h.Location, \"m\")` with `sheddriver.AppendSettleRecord`. Assert that `arbiter.Closed` is true for a spawn a minute before the record and false for one a minute after. Remove `shedrun.RunDir(h.Location, \"m\")` before the subtest ends, since the next subtest expects a hub with no run. Rename the subtest so its name covers both checks. Then drop the sentence in _lym/landing/summary.md that says the batten wiring has no test of its own."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:28
    summary: "The change description does not name the changed test TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet among what was not run."
    fix: "Add to _lym/landing/summary.md, before `## Merge danger`, a sentence naming `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` as not run with the change, and the call that runs it: `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:33
    summary: "The blast radius names shedarbiter, but the diff also rewrites the stop notices every driven run sends, which live in sheddriver."
    fix: "Change the line to `**Blast radius:** sheddriver`, the package that drives both recipes, calls the arbiter and builds the notices."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/sheddriver/doc.go:103
    summary: "The package doc says only the open tackler attempt is counted from the settle records, but the open arbiter attempt now is too, and the header of settle.go names neither."
    fix: "In the paragraph of internal/sheddriver/doc.go that opens `The settle records at`, write `the open tackler and arbiter attempts` for `the open tackler attempt`. In the header of internal/sheddriver/settle.go, add that whether an attempt was already handed to the run's parent is read from these records."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedarbiter/call_test.go#TestCall_Rerun
    summary: "The comment on TestCall_Rerun says the call spawns nothing, which the new row with one start contradicts."
    fix: "Delete the two-line comment above `func TestCall_Rerun`; a test function carries no docstring."
---

The diff fixes the reported defect on the Go driver's path.
An arbiter attempt handed to the parent no longer settles a later stop at the same key, and the notices now carry the stop's own reason.
For a fixer escalation that reason holds the path of the fixer's report.
No finding blocks. F1 and F2 are two remaining ways to the same stale verdict.

I judged the code by reading it.
The one test I ran is `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which passed.

### [MEDIUM] A restarted driver treats the second arbiter attempt as closed

**Location:** `internal/sheddriver/drive.go`, `resumeOpenAttempt` and `attemptClosed`

**Issue:** `arbitrate` appends the spawn record only after `Judge` returns.
While attempt 2 runs at a key whose attempt 1 was handed back, the newest spawn record is still attempt 1's, and the hand-back is later than it.
A driver restarted in that window reads the key as closed and steps the row beside the live arbiter.
If the row halts at the same key again, `Call.Settle` tests attempt 2 by its own `SpawnedAt`, finds it open and returns its verdict on the earlier halt.
Before this diff the arbiter had no second attempt at one key, so the state is new for it; the tackler already had it.

### [MEDIUM] The llm driver's stops still get the earlier question

**Location:** `internal/loomcli/commitrecords.go`, `commitRecordsCmd`

**Issue:** `Closed` reads hand-back records, and only the Go driver writes them.
A loom run seeded with `driver: llm` runs `lym loom arbiter` at a blocked stop and parks with `lym loom commit-records --park`, which appends none.
Its next stop at the same key returns the old verdict, and the driver posts the old question.
The expected behaviour covers any stop's post, and the change description states the gap without closing it.

### [LOW] A failure hand-back sends an empty or meaningless reason

**Location:** `internal/sheddriver/drive.go`, `reportFor`

**Issue:** `handBackFailure` builds a zero `Stop` when the status does not read, so the notice says `Reason: .`.
When a step fails to run over a status that still reads running, it says `Reason: running.`.
The cause is only in the report's rules.

### [LOW] Batten's notice hold ignores hand-backs

**Location:** `internal/arbiterstop/holdreading.go`, `HoldReading`

**Issue:** `StopHold` ends the hold on any applied mark, without comparing its time with the stop's.
That was right while a repeated stop at such a key was always refused.
Now the stop can get a fresh arbiter, and until its attempt record exists a poll can send batten's notice before the arbiter has judged.

### [LOW] The run-stopped notice's reason is untested

**Location:** `internal/sheddriver/drivehandback_test.go`, `TestDriveHandBack`

**Issue:** The new assertion covers the question form only.
The one check of the run-stopped form, in `drive_test.go`, matches `Run run-1 stopped; stop report ` and nothing after it.
This form is what the parent gets when no question was written, which is the second half of the expected behaviour.

### [LOW] Batten's Closed wiring is untested

**Location:** `internal/battencli/beamflow_integration_test.go`, `MemberAgentsAreToldTheRunsParentOrch`

**Issue:** The loom wiring is tested against real records, and batten's closure is not.
The named subtest already builds batten's arbiter dependencies, so the check needs no new test.

### [LOW] A changed test that was not run is not named

**Location:** `_lym/landing/summary.md`

**Issue:** The latest passing verify call did not run the changed file-length test, and the change description does not say so.

### [LOW] The blast radius is too narrow

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** A mistake in `driveNotices` or `HandedBackSince` breaks the stop notices or the tackler's reuse of attempts, neither of which is in `shedarbiter`.

### [NIT] The sheddriver docs name only the tackler attempt

**Location:** `internal/sheddriver/doc.go`, `internal/sheddriver/settle.go`

**Issue:** The arbiter's open attempt is now read from the settle records too.

### [NIT] The comment on TestCall_Rerun is stale

**Location:** `internal/shedarbiter/call_test.go`, `TestCall_Rerun`

**Issue:** It says the call spawns nothing, and the added row expects one start.

## Focus answers

- **Hand-back coverage:** every Go-driver hand-back goes through `handBackAs`, which appends the record before the notices.
  A hand-over writes none on purpose, since the successor reuses the attempt.
  The llm driver writes none (F2).
  A failed append is logged and leaves the attempt open.
- **Re-entry without a new halt:** a restart after a hand-back steps the run first, so any later arbiter call belongs to a new stop.
  A hand re-run of `lym loom arbiter` after the hand-back can spawn within the budget, and the help text says so.
  The restart in the middle of a second attempt is F1.
- **Same staleness elsewhere:** the tackler already had the rule, and the relay, the report's question and the reason come from the current stop.
  The notice hold is F4.
- **A halt with no written question:** the notice carries that halt's reason and stop report, and a fixer escalation's reason names the fixer's report.
  The failure case is F3.
- **Notice text:** whitespace is folded to one line, and nothing shortens a long reason.
  A reason that ends in a period prints two, which I did not raise.
  The run-stopped form is F5.
- **Regression coverage:** by reading, the rerun row and the loom subtest each fail without the fix, since the old code returns the old attempt with no start and no refusal.
  The renamed subtest keeps its network-wait checks.
  Batten's wiring is F6.

## Rejected

- `attemptClosed` and `OpenAttempts` sending a repeated stop to the arbiter instead of the tackler after an applied tackler resume: this was so before the diff, and it selects no question.
- A cap on the length of the reason in a notice: the text is bounded by the halt reason, and the limit found on a message body is 64 KiB.
