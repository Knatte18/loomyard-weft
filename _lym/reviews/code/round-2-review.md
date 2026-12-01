---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: The decision record lists no added entry, so the parent's ruling on the DoneWrite stand-in has not been recorded. The seam replacement is unchanged at parentpush_integration_test.go:780-787.
  - id: F2
    status: resolved
    answer: "AFailedDoneWriteHoldsBackNoPushOfALaterLanding now asserts IntervalS == 120. A nil return from settleParent makes recordAttempt write the base of 60 (run.go:373-374), and awaitInterval then waits on the fake Wait, so the assertion fails while errPassWaits still returns."
  - id: F3
    status: resolved
    answer: "ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin covers the skip. Without it, pushParent would allow one's tip, and PushPrimeCodeTip goes straight to pushClassified, which pushes the ceiling SHA with PushCommit (pushclassified.go:315-317). That path has no on-origin check: pushSideDetached's check (coalesce.go:72-76) is not on it. A push behind origin's tip is refused, and either the non-owed error fails f.pass or the recorded failure fails requireRefusal(). This is read from the code, not run as a mutation. The way it fails the done write is a stand-in, raised as F7."
  - id: F4
    status: resolved
    answer: ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError calls the real DoneWrite seam and asserts an error that is not ErrTaskNotFound with the run not done. The way it provokes that error is a stand-in, raised as F7.
  - id: F5
    status: resolved
    answer: The row ALandingOfADoneRunOriginLacksIsRecorded marks the entry done through SetStatusPushed with the tip off origin and wants one landing, so a landingSettled that ignored OriginHolds fails it.
  - id: F6
    status: resolved
    answer: "SettleRefused now returns clearRecordedGap's result when no refusal stands, and owed(unsettled) only after held.record succeeds (parent.go:693-699). The doc line at :677 says so. settleIfRefused therefore logs its Fail line only while a refusal stands."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: decision
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush
    summary: "The subtest AFailedDoneWriteHoldsBackNoPushOfALaterLanding still replaces deps.Parent.DoneWrite with a function that returns a hand-written error (`the board is busy`) for run one. That stands in for the board module's output, which PATTERN-test-stand-ins forbids."
    fix: "Choose one. (a) Provoke the done-write failure in the real board module through state it reads, as PATTERN-test-stand-ins allows: remove a file or make it unreadable, or write state through the module's own writer. Keep the subtest's assertions that origin reaches two's tip, that one's landing still stands and that IntervalS is 120. Unverified: no state was found that fails run one's SetStatusPushed alone. A whole-board failure such as permkit.Chmod(t, filepath.Join(f.h.BoardDir(), \"board.json\"), 0) also fails two's done write, so the assertion on two would become `two not done, both landings standing`. It is also unverified that prepareParent's PullBolt refresh and pushParent's owner reads pass over an unreadable board.json. (b) Keep the stand-in, with the run's parent recording the departure from PATTERN-test-stand-ins as an accepted exception, since no real-state route was found. Fact appended this round: the round-1 fixer's failDoneWriteOf helper is no real-state route either; see F7."
  - id: F7
    severity: BLOCKING
    class: design
    location: internal/loomcli/parentpush_integration_test.go#failDoneWriteOf
    summary: "failDoneWriteOf rewrites the bytes of the board module's board.json by hand, giving the entry `depends_on: [ghost]`. Store.validateWrite refuses to write that state itself (internal/boardengine/store.go:503-506, `dangling dependency`). PATTERN-test-stand-ins says a record of another module is written by that module's own writer and the test edits no byte of it, so this helper is a forbidden stand-in. It drives two new subtests: ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin and ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError."
    fix: "Delete failDoneWriteOf, together with the encoding/json import if nothing else uses it. In both subtests, provoke the board's failure through state it reads that the pattern allows, by making the board file unreadable with permkit.Chmod (internal/testkit/permkit, which restores the bits in a cleanup). In ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError, call permkit.Chmod(t, filepath.Join(f.h.BoardDir(), \"board.json\"), 0) before f.deps(target).Parent.DoneWrite(\"one\"). Assert err != nil and !errors.Is(err, boardengine.ErrTaskNotFound). Then restore the mode with os.Chmod(path, 0o644) before f.done(\"one\"), since f.done reads board.json through ReadTasks and fails the test on a read error. In ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin, make the same chmod after the push, and restore the mode before the assertions that call f.done. Unverified: that OpenHub, the PullBolt refresh in prepareParent and the RunOwner reads in settleOnOrigin and pushParent get past an unreadable board.json, so that the pass reaches DoneWrite and pushParent rather than ending earlier. ReadOwners' source file was not read. If the pass ends before pushParent, the second subtest no longer reaches the skip at internal/runpusher/parent.go:563-566, and the gap goes to the parent with F1."
---

### [BLOCKING] The DoneWrite seam is still replaced by a hand-written board error

**Location:** `internal/loomcli/parentpush_integration_test.go#TestParentPush`, lines 780-787

**Issue:** `AFailedDoneWriteHoldsBackNoPushOfALaterLanding` swaps the real `DoneWrite`, which production fills from the board module through `parentSeams`, for a closure that answers `the board is busy` for run `one`.
That is not a pass-through wrapper: it fabricates the board's failure.
PATTERN-test-stand-ins requires that another module's error be provoked in the real module, through the state it reads.
The parent has not ruled on this held finding, and the decision record holds no added entry.

### [BLOCKING] failDoneWriteOf hand-edits board.json into a state the board refuses to write

**Location:** `internal/loomcli/parentpush_integration_test.go#failDoneWriteOf`, lines 109-140

**Issue:** The round-1 fixes for F3 and F4 needed a run whose done write fails.
To get one, the helper decodes `board.json`, adds `depends_on: ["ghost"]` to the entry and writes the file back.
`board.json` is the board module's record, and the state the helper builds is one the module's own `validateWrite` refuses (`store.go:503-506`), so the board never writes it.
The fixer's disposition calls this "the board module's own refusal".
The refusal is real, but the state that triggers it is hand-written, which is the case PATTERN-test-stand-ins forbids: "The test edits no byte of either."
Both subtests that call the helper pass under tier1 (`lym gate test --tier 1 ./internal/loomcli`, 51 passed), and the rule binds regardless.

## Focus departures

- "internal/runpusher/parent.go pushParent, the skip of an unsettled landing whose tip origin holds: check whether a test fails when the skip is removed while origin's branch is ahead of that tip."
  I may not edit target files, so the skip was not removed and run.
  The verdict on F3 comes from reading `PushPrimeCodeTip` and `pushJob.push` (`internal/fabricengine/landing.go:38-53`, `pushclassified.go:309-319`): a ceiling push behind origin's tip has no on-origin guard on that path and reaches git as a refused push.
