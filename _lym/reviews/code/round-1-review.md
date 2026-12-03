---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/run_test.go#TestCallFailures_NameTheFailedRunsAndKeepTheFirstFailuresCode
    summary: The row ACrashAloneClosesWithTheRunnerCrashLine takes its wantClosing from gateslot.RunnerCrashLine, the helper unjudgedRuns.closingLine itself calls, so the row checks only the joined argument and never the closing line's wording.
    fix: "In internal/gatecli/run_test.go, row ACrashAloneClosesWithTheRunnerCrashLine, replace wantClosing: gateslot.RunnerCrashLine(\"tier6 (exit 134, SIGABRT)\") with the literal line that helper renders, built from runnerCrashPrefix (internal/gateslot/runlog.go:39) and the format at internal/gateslot/runlog.go:474: \"lym gate test: runner crash: tier6 (exit 134, SIGABRT); every failed run ended on a signal with no failing test, in its run and its one rerun, so no test judged the code; way forward: re-run the same command, and when the runner crashes again, look in the runs' logs for a fault of the runtime itself, such as a .NET CLR or Go runtime error\"."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/cli.go:69
    summary: The newCommand doc comment still says seams holds the bounds and launcher of a capped call's front, but seams now also carries every call's slot poll (cli.go:122), which the detachSeams type comment was updated to say.
    fix: "In internal/gatecli/cli.go:69, change the line to: // seams holds the bounds and launcher of a capped call's front, and the slot poll of every call."
---

### [LOW] A crash-line row takes its expected value from the helper under test

**Location:** `internal/gatecli/run_test.go`, `TestCallFailures_NameTheFailedRunsAndKeepTheFirstFailuresCode`, row `ACrashAloneClosesWithTheRunnerCrashLine`

**Issue:** `wantClosing` is `gateslot.RunnerCrashLine("tier6 (exit 134, SIGABRT)")`.
`unjudgedRuns.closingLine` (`internal/gatecli/closing.go`) renders its output through the same `gateslot.RunnerCrashLine`, so a change to that line's wording cannot fail the row.
The rubric's test economy counts this as a tautological expected value.
The row still pins the joined argument, so the defect is small.

### [NIT] The `newCommand` doc comment misses the slot poll that `seams` now carries

**Location:** `internal/gatecli/cli.go:69`

**Issue:** `cli.go:122` now reads `slotPoll: seams.slotPoll`, and the diff updated the `detachSeams` type comment in `detachfront.go` to say the seams carry "the slot poll of every call".
The `newCommand` parameter line was not updated and still describes `seams` as the front's bounds and launcher alone.

## Holistic review

I judged the diff against the decision record's `## Goal` and its three `Added after Discussion` entries.

- **Production refactors keep the old behaviour.**
  - `callFailures`, `haltExitCode`, `printFailedRuns`, `stopsCall`, `stopOnFailLine`, `failedRunLabel` and `unjudgedRuns` moved to `closing.go` verbatim, and `runTest` reads `failed.code` exactly where it read `code`.
  - `gateLoadRefusal` reproduces each of `loadGate`'s wordings and its `loadErr` choice.
  - `callExit` gives `128 + signal` as `exitAfterSignal` (`run.go:991`) did, and the abandoned line is still written only without a signal.
  - `farmStatusOf` and `dropUnconcernedWatched` are the old bodies.
- **Production durations are unchanged.**
  - `frontPollPeriod` is still `time.Second` (`detachfront.go:61`), and `frontPoll()` falls back to it.
  - `slotPoll` is zero in production, so `gateslot.Pool` keeps its 2 s `defaultPoll` (`pool.go:49,276`).
  - The `PATTERN-daemon-wakeups` background's account of the front polling once a second stays true.
- **The `internal/shuttleengine` change is licensed.**
  The Goal asks for broad flows in place of tests that wait out production durations, and the testing rules require such durations to be injectable.
  `AwaitAnyEvery` is the seam that lets the front's exit poll take the test's period, and `AwaitAny` keeps `pollFloor`.
- **File lengths.**
  `run.go` (1042), `scope.go` (1029) and `detachfront.go` (1054) match their lowered ratchet entries.
  The new files `closing.go` (169) and `guardscan.go` (77) are under the cap.
- **The change description against the Goal's Report.**
  - It gives the before and after medians (71.9 s and 81.5 s), honestly says the after runs' load average of 29 to 51 keeps them from isolating the change, and claims no time improvement.
  - It gives the top-level test counts before and after.
  - It lists the behaviours that nothing still reaches.
  - Its seven timing runs (three before, four after with one failed run) fit the run cap and the parent's grant.
  - Leaving `package_budget_exempt` to the parent matches the Goal.
- **The farm cut.**
  It follows the merge of main and the parent's second added entry, and the description says so under Design decisions.
- **`budget_integration_test.go`** now sleeps 1.1 s against a 1 s budget.
  This narrows the margin but cannot admit the failure the test rules out, since load only lengthens the sleep.
- **The `cardverify_integration_test.go` header** now says Tier 1, matching the `tiergate.Require(t, 1)` the test held at the base.

## Rejected

- code-affected-set F2 (LOW): `AwaitAnyEvery` takes any period with no one-second floor.
  Rejected: its one production caller passes the 1 s `frontPollPeriod`, the wake rule speaks of production waits, which are unchanged, and a floor would defeat the test seam the export exists for.
- code-tests finding 2 (LOW): `TestFarmStatusNamesTheHoldOfTheFarmsQueue` starts a listener per row.
  Rejected: the diff neither adds nor changes that test, and the rubric's test economy covers only tests the diff adds or changes.
  It is a tier-0 test whose listener starts in-process through `farmkit.StartOnFreePort` and spawns no process.
  It also reaches `farmStatus`'s read of the listener's own state file, which `farmStatusOf` does not.
- Loosened checks with no `Loosened-Check:` trailer: the elapsed-time bounds, the invocation counts and the other assertions the change description lists as no longer reached.
  Rejected: the Goal asks for narrow tests to be deleted and for exactly this list of unreached behaviours in the description.
  None of the listed items guards against data loss or corrupted state.
  The lease's max-wins rule, the one that guards run state, moved to tier-0 rows of `writeLease`.

## Focus departures

- "Shared-hub flows (scopes, test_integration, detachfront, farmrun, pair, redfirst): look for state leaking between steps …" and "Tier-0 rows added (… trx_test.go, tierrun_test.go …)": the handler read the production diff and the tier-0 rows of `run_test.go`, `scope_test.go`, `only_test.go`, `detachrun_test.go`, `farm_test.go` and `farmroute_test.go`, but not the integration-test pieces or the `trx_test.go` and `tierrun_test.go` hunks.
  For those, the review relies on the code-tests lens's reads of `strayfiles_integration_test.go`, `green_integration_test.go` and the poll-seam wiring.
  Hub reset between flow steps was not checked step by step.
