```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens review of the diff — per critical behaviour, the test that pins it, or none, plus findings.

**Per critical behaviour: pinning test**

- Routing rule (five D3 conditions, fall back for beam/prime/run-parent): `orchroute.TestRunPostReceiver` (`runpost_integration_test.go`) pins it. It is a broad table at tier1. Rows cover level off, dobby lock free, tick stale, tick absent, a post naming a beam, a post naming the prime, a run whose parent is another run, and an orch with no strand recorded. The "program has read" condition is not tested. The "signed as the module" case is not tested in this table either; it is the same module-signed path, since the rule takes no sender. Neither is a critical behaviour (neither breaks a record), so no finding.
- Reroute reaches creel as a post with `Fallback` and holds the asker's turn end: `creelcli` `TestCreelCLI` subtest "post --parent from a run goes to its dobby's autonomy module…". `orchcli.TestNotifyHalt_CarriesTheRunsAutonomy` pins the notice paths, including the new `run` tags on `NotifyAsker` and `NotifyFrom`, at halts and off.
- Program-held question counts as open and awaited: `creelengine.TestStore_AwaitsReply` and `TestStore_OpenQuestions`, with rows for a held question with and without a fallback.
- Program settle-unanswered, with its refusals: `TestStore_SettleUnanswered` and the daemon protocol row.
- Fallback sweep (a stale post moves, an unread post moves, a mark postpones it): `TestScheduler_FallbackMovesAStaleProgramHeldPost`.
- Mark and fell-back records survive carry and replay (`MarkedAt`, `Fallback` in carried snapshots): **none**. A break here makes a moved or marked post revert after a journal rotation, which corrupts the run state. See F1.
- Module relay across a restart; fenced quote; forward settled unanswered by chases and by `holder-gone`; chase line adds no item; `ErrNoOrchStrand` preserved; direct post at off; hub events: `autonomyengine.TestModule_RelaysAQuestionThroughTheOrch`, one broad tier0 test, as the Added entry requires. It does not assert that a settled original's entry leaves the relay record, or that a reply to a gone asker is dropped. The first goes unpinned and the record would grow without bound. That is not data loss or a wrong state, so no finding.
- Quote fence length and stamp stripping: `TestWriteForward_QuotesTheOriginalUnderItsInstruction`.
- Tick record freshness bound: `TestTickRecord_FreshUntilStaleAfter`.
- `QuestionChaseID` against the chase line's format: `TestQuestionChaseID_ReadsAQuestionStallsChaseLine`.
- Dobby wiring, with run notices through the module and a tick record from each dobby's tick: `beamcli` `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` and `TestHubDobbyDeps_TicksStartThePrimesPushersAndRunEveryModule`.
- Autonomy-route row values: `stopclass.TestDecide_ActionRows`.

**Findings**

F1. Severity MEDIUM, class design.
- Location: `internal/creelengine/fold.go` (carryRecords at line ~812, applyCarried at line ~688). A test file would be `internal/creelengine`, beside the existing carry or replay tests.
- Summary: the new `Fallback` and `MarkedAt` fields carried through the journal snapshot have no test. A dropped field would silently lose a post's fallback strand, or its tending mark, after a journal rotation. The sweep would then never move the post, or would move it early.
- Evidence: the diff adds `Fallback: msg.Fallback, MarkedAt: msg.Marked` in `carryRecords` and the matching reads in `applyCarried`. The only new creel tests are `fallback_test.go`, the awaitsreply and settle tests, and `server_test.go`. None of them rotates or replays the journal.
- Suggested fix: add a case to the existing carry or replay test, by row or assertion, that carries a fallback-bearing marked post and asserts both fields after the replay.

F2. Severity LOW, class consistency.
- Location: `internal/creelengine/awaitsreply_test.go` (`TestStore_SettleUnanswered`), `internal/creelengine/server_test.go` (the settle row in `TestDaemon_Protocol`).
- Summary: the daemon protocol row for settle-unanswered repeats the store-level success and repeat-refusal assertions in `TestStore_SettleUnanswered`. The protocol test only needs to pin that the verb is wired.
- Fix: keep the protocol row to a single success call, the way the `MarkHeld` row does, and drop its reason and repeat-refusal assertions. The store test already covers both.

Throwaway repositories created: none.

Tool calls: none; my inherited context already held everything I needed.
