---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go#handBackRefusedAttempt
    summary: With the status unreadable or absent after a refused attempt, the hand-back falls back to the refusal envelope's empty stop key, so it records no facts, carries no settle stamp, leaves the arbiter attempt open for a restart to resume, and no test reaches the branch.
    fix: "In `handBackRefusedAttempt` (internal/sheddriver/drive.go), when `ReadStatus` errors or finds no status and `d.judged` is true, give the fallback stop the judged stop's key: set `stop.CurrentProducer`, `stop.HistoryLength` and `stop.LoopState` from `d.judgedKey` (the same `goDriver` fields `arbitrate`'s caller in `settleStop` sets before the arbiter judges). `ensureTracked` then finds the stop tracked under the identity the record holds open, so `stamped` and `recordHalt` record the facts and the hand-back's settle record at that key closes the attempt in `attemptClosed`. Update the doc comment's last sentence to match. Add a test in internal/sheddriver/stopidentity_test.go beside `TestGoDriver_RefusedArbiterAttemptKeepsTheEscalation`, as a table row of it, where the status read after the refusing step fails; `haltRun` has no seam for that today, so add a field such as `statusErrAfterStep error` that the `ReadStatus` stand-in in `driveHaltRun` returns once `stepsTaken` reaches the step count, and assert the hand-back's settle record carries the judged key, identity and class and that the notice is stamped. Note that `recordHalt` re-reads the status and counts without history when that read fails, so the row's expected `halts_at_row` is the count from the settle records alone."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity_test.go#TestGoDriver_RefusedArbiterAttemptKeepsTheEscalation
    summary: The deferred `closeStop` also means a step that fails to run, or whose envelope does not decode, after it was handed an attempt now hands back under the judged stop's identity instead of a fresh one, and no test pins that changed behaviour.
    fix: "Add a row, in the same table F1 makes of `TestGoDriver_RefusedArbiterAttemptKeepsTheEscalation`, whose second step returns an error. `haltRun`'s `Step` stand-in only returns envelopes today, so add a field such as `stepErrs []error` that `driveHaltRun` returns for the matching step. Assert the hand-back settle record carries the judged stop's identity, class `review-escalation` and history index 1, that the stop record's facts are recorded, and that the notice is stamped."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity.go#openFoundStop
    summary: When the stop record and the settle records are both unreadable, `openFoundStop` opens no identity, but the later hand-back's `ensureTracked` opens a fresh one and overwrites the record, so the doc's "none when the settle records are unreadable too" does not hold at the hand-back, and no test reaches the branch.
    fix: "Reword the last line of `openFoundStop`'s doc comment (internal/sheddriver/stopidentity.go) to say that with the settle records unreadable too it opens none before the first step, and the stop then takes a new identity when the driver tracks or hands it back. Add a `TestGoDriver_BrokenHaltStores` row with a corrupt stop record and a settle file that cannot be read, such as a directory at the settle path, and a refused blocked start, asserting the one hand-back notice and no `opened` record. `driveHaltRun` calls `t.Fatalf` when `ReadSettleRecords` fails at its end, so add a `haltRun` field that skips that read for this row and leaves `outcome.settle` empty, and skip the row's `wantActions` check accordingly."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity_test.go#TestGoDriver_BrokenHaltStores
    summary: Neither the newest-record-wins rule of `settledStopAt` nor its skipping of a settle record with no stop identity is pinned; the new row seeds a single record that carries an identity.
    fix: "Add a `TestGoDriver_BrokenHaltStores` row next to \"an unreadable record gives the found stop the identity its settle records name\", with the same run, seeding three records at `entrylessKey` in order: a hand-back of class `unnamed` under `earlier-0`, one under `earlier-1`, and a go-rule re-step with an empty `StopID` and an empty class. Expect `halt: Build/earlier-1` and `halts_at_row: 2` in the stamp, and actions hand-back, hand-back, restep, hand-back."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go#handBackRefusedAttempt
    summary: "The doc comment says the hand-back at the status's stop keeps the identity and class of the stop the arbiter judged, which holds only while the status still shows that stop; at a moved status the hand-back opens a fresh identity classified without facts."
    fix: "In `handBackRefusedAttempt`'s doc comment (internal/sheddriver/drive.go), change \"which keeps the identity and class of the stop the arbiter judged\" to \"which, while the status still shows the stop the arbiter judged, keeps that stop's identity and class\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go:318
    summary: The new comment in `run`, and the matching doc.go sentence, say a step handed an arbiter attempt closes the open stop only once it took the attempt, yet a busy step, which never takes it, closes the stop too.
    fix: "In internal/sheddriver/drive.go at the comment above `if attempt == \"\"` in `run`, write that a step handed an arbiter attempt closes the open stop after the step unless the step refused the attempt. In internal/sheddriver/doc.go, change \"closes it only once the step took the attempt\" to \"closes the open stop after the step unless the step refused the attempt\"."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/sheddriver/drive.go:174
    summary: The `Deps.StopRecord` doc names only the derived identity for an unreadable record, leaving out the new identity opened when no settle record names the stop.
    fix: "Extend the line in internal/sheddriver/drive.go to: \"A record that cannot be read gives the found stop the identity the settle records last name at its key, and a new one when none names it.\""
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/sheddriver/stopidentity.go:92
    summary: "The `loadStops` Warn says the driver is starting a fresh record, while the driver now first takes the found stop's identity from the settle records."
    fix: "Change the Warn message in `loadStops` (internal/sheddriver/stopidentity.go) to \"sheddriver: drive: the stop record is unreadable; rebuilding it from the settle records\"."
---

The diff closes the board entry's three gaps. A refused arbiter attempt is handed back under the judged stop's identity and class, with facts and stamp. An unreadable-facts stop takes the `unnamed` class and counts through its `Awaiting` entry. An unreadable stop record derives the found stop's identity from the newest settle record at its key. The `Root-Cause:` trailers name the defects the diff removes. No finding blocks.

### [MEDIUM] A refused attempt with no readable status still hands back with no facts

**Location:** `internal/sheddriver/drive.go#handBackRefusedAttempt`
**Issue:** The fallback stop is the refusal envelope's, whose key is empty, so `ensureTracked` skips it and `stamped` and `recordHalt` find no open stop at its key. That path keeps every symptom of board item 1: no facts, no `settle:` stamp, no row. The hand-back's settle record names no key, so `attemptClosed` leaves the arbiter attempt open and a restarted driver resumes the attempt that was just refused. The driver still holds the judged key in `judgedKey`. No harness can fail the status read after a step, so no test reaches the branch.

### [LOW] The step-failure path after a handed attempt changed with no test

**Location:** `internal/sheddriver/stopidentity_test.go#TestGoDriver_RefusedArbiterAttemptKeepsTheEscalation`
**Issue:** Because `closeStop` now runs only after the step, a `Step` error or an undecodable envelope after an attempt hands back through `handBackFailure` under the judged stop's identity. That is an improvement, but nothing pins it.

### [LOW] Both records unreadable: the doc overstates, and no test runs it

**Location:** `internal/sheddriver/stopidentity.go#openFoundStop`
**Issue:** With the settle records unreadable too, `openFoundStop` opens nothing, but `handBackAs` → `ensureTracked` opens a fresh identity at the hand-back. The doc says "none", and no row reaches the branch.

### [LOW] `settledStopAt`'s choice of record is unpinned

**Location:** `internal/sheddriver/stopidentity_test.go#TestGoDriver_BrokenHaltStores`
**Issue:** The single seeded record passes whether the newest or the oldest record wins, and whether a record with no identity is skipped or not.

### [LOW] The refused-attempt doc claims more than a moved status gives

**Location:** `internal/sheddriver/drive.go#handBackRefusedAttempt`
**Issue:** At a status that moved to another key, `ensureTracked` opens a fresh identity with the class read without facts, so the judged stop's identity and class are not kept.

### [LOW] A busy step closes the stop the comment says stays open

**Location:** `internal/sheddriver/drive.go:318`
**Issue:** `attemptRefused` is false whenever `attemptHeld` is false, so a busy envelope reaches the `closeStop` at drive.go:333–335 although it never took the attempt. The behaviour matches the code before the change. The new comment and the doc.go sentence misdescribe it.

### [NIT] `Deps.StopRecord` leaves out the fallback

**Location:** `internal/sheddriver/drive.go:174`
**Issue:** The field doc covers the derived identity but not the new identity opened when no settle record names the stop, which `openFoundStop`'s doc and doc.go carry.

### [NIT] `loadStops`'s Warn is stale

**Location:** `internal/sheddriver/stopidentity.go:92`
**Issue:** "starting a fresh one" no longer says what follows, since `openFoundStop` rewrites the record with the identity the settle records name.

## Rejected

- code-scope finding 1, the new identity opened when no settle record names the stop: the board asks the driver to derive the identity from the run state so that a halt does not count twice. When the run state names no identity, nothing counted the stop, and opening one matches the readable-record path with no open stop (`TestGoDriver_HaltCountCountsEarlierStops`, third row). No double count follows, so the change builds item 3 rather than leaving it.
- code-correctness finding 3, the newest settle record at a recurring key belonging to an earlier stop: the change description names this window as a design decision. It needs a driver killed between a step and its tracking, with an unreadable stop record as well. The readable path conflates a step run outside the driver in the same way.
- code-tests finding on the resumed-open-attempt case: `openFoundStop` runs once before both `resumeOpenAttempt` and `checkBlockedStart`, so the refused-blocked-start row already pins the one behaviour both cases share.
- code-tests finding on the classes `countsAsHalt` excludes, named on an `Awaiting` entry: `haltHandedBack` gates on the shared `countsAsHalt`, whose exclusions the entryless rows of `TestCountAtRow` already pin. The empty class, the one an awaiting stop takes in practice, is pinned at the Awaiting entry itself.
- code-tests' MEDIUM severity for the both-unreadable branch: it is kept as F3 at LOW. The branch keeps the behaviour from before the change, and a settle-file read fails only on an I/O error, since undecodable lines are skipped.

On the focus directive's `TestGoDriver_BrokenHaltStores` entry: 2 is the right count. The found failed stop, which no settle record names, and the step's new failure at the same key are two entryless stops, and the readable-record path counts the same scenario the same way. Changing an exact expected value is no widened check, so no `Loosened-Check:` trailer is needed. The change description's claim that every new test or row fails on the code before the change holds: each was traced through the base code.
