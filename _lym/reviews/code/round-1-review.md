---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/stop.go#RecordInterruptedStop
    summary: RecordInterruptedStop returns nil for every FindRun error, so an unreadable run-dir root or a damaged run.json is swallowed and stopOrch's warning never fires in exactly the cases where the keep is lost
    fix: "In RecordInterruptedStop, replace `if err != nil { return nil }` after FindRun with: return nil only when errors.Is(err, ErrNoRunRecord) (declared in internal/shuttleengine/rundir.go, same package); otherwise return the error wrapped as fmt.Errorf(\"shuttle: record the stop of strand %s: %w\", guid, err), so stopOrch logs it. findRunByStrand returns a plain error, not ErrNoRunRecord, both for a failed ReadDir and for a scan with unreadable directories, so both reach the caller. Keep the doc line \"A guid with no run record has nothing to record\" and add one stating that any other failure to find the run is returned."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/orchcli/moveaccount_integration_test.go:100
    summary: The wiring c.recordStop = c.runner.RecordInterruptedStop that delivers the fix is pinned by no gated test, since TestStop fakes recordStop and stopOrch skips a nil recorder silently
    fix: "In the tier1 test in internal/orchcli/moveaccount_integration_test.go that calls wireCLI (line ~100), add an assertion after wireCLI succeeds: if c.recordStop == nil { t.Error(\"wireCLI left recordStop nil; want the runner's interrupted-stop recorder\") }. Unverified: that a stronger assertion calling c.recordStop(\"g1\") on that test's seeded run.json would read back stopped and interrupted, since the seeded record carries no outcome or output files."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/stop_test.go#TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep
    summary: The new test's sweepOrphans half duplicates the interrupted-run row of TestSweepOrphans_AgeGuardAndLiveGuid in rundir_test.go, which already pins that the sweep keeps a stopped, interrupted record with a session
    fix: "In TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep, drop the setDirMTime and sweepOrphans call and their assertion (the last block of the test), rename the test to TestRecordInterruptedStop_RecordsTheStopAndLeavesTheStrand, and reword its doc comment to state what it still pins: the record reads stopped and interrupted, no strand is removed, and a guid with no run record is no error. Unverified: that TestSweepOrphans_AgeGuardAndLiveGuid's interrupted-run row still fails when the runOutcomeStopped keep in sweepOrphans is broken."
---

### [LOW] RecordInterruptedStop swallows every FindRun error

**Location:** `internal/shuttleengine/stop.go#RecordInterruptedStop`

**Issue:** The doc says only a guid with no run record has nothing to record, but the code returns nil for any `FindRun` error.
`findRunByStrand` (`internal/shuttleengine/rundir.go:323-356`) returns a plain error for a failed `ReadDir` of the root and for a scan that met unreadable records, and only its not-found answers satisfy `ErrNoRunRecord`.
When the orch's own `run.json` is damaged, the stop records nothing and `stopOrch`'s warning (`internal/orchcli/stop.go:120`) stays silent, which is the case the warning exists for.

### [LOW] No gated test pins the recordStop wiring

**Location:** `internal/orchcli/moveaccount_integration_test.go:100`

**Issue:** `TestStop` replaces `c.recordStop` with a fake, and `stopOrch` skips a nil recorder (`internal/orchcli/stop.go:118`).
Dropping `c.recordStop = c.runner.RecordInterruptedStop` (`internal/orchcli/cli.go:265`) would bring the bug back with every tier0 to tier2 test green; only tier3 smoke tests, which no gate runs, drive `orch stop` on the real wiring.

### [LOW] Sweep assertion in the new stop test duplicates the sweep table's interrupted-run row

**Location:** `internal/shuttleengine/stop_test.go#TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep`

**Issue:** `TestSweepOrphans_AgeGuardAndLiveGuid` (`internal/shuttleengine/rundir_test.go:322-345`) already pins that a stopped, interrupted record with a session survives the sweep with its strand gone.
The new test's record assertions already pin the state the sweep reads, so its `sweepOrphans` block re-tests an existing row.

## Rejected

- code-correctness F2 (record written and session end reported before a failed strand removal in `stopOrch`): `StopStrand`'s `stopRecorded` takes the same record-then-remove order by design, the orchcli runner installs no session-end hook (`SetSessionEnd` is called only from loomcli, battencli and gatecli wiring), and no orch reader attaches to its own run, so the order costs nothing here.
- code-scope LOW (`accountkit.SeedHome` in orchcli's `TestMain` traces to no goal point and the change description omits it): it is test-support hermeticity for the package whose tests the diff changes, needed for a gate run of it to be independent of the host's registered accounts; it changes no product behaviour and the change description claims nothing false about it.

## Focus verdicts

This round departed from no focus directive. Each focus entry was settled as follows:

- The `setAside(spec.ResumeRunDir)` in `Runner.start` is licensed: the orch's resume is an `Unawaited` start naming `ResumeSessionID`, so neither `takesPlace` nor crash resume ever sets the old run aside, and without the line every stop-and-resume cycle would leave a directory the keep holds for good. It runs only after `launch` returns nil, past `awaitStartup`, and a failed or retried resume leaves the old run resumable. The orch state, PR-Review and sampler records each re-record the new run directory after a start, so none resumes from the set-aside one.
- `stopRecorded` keeps its prior behaviour: a record error returns with the strand untouched, and the removal follows the record. The `toldErr` guard matches every other public `Runner` method.
- `stopOrch` handles `st.Strand == ""` and a nil recorder by recording nothing, and logs a failed record; a recorded stop reaches the `runOutcomeStopped` keep in `sweepOrphans`, since the orch's sentinel output is never written and the record goes to stopped and interrupted.
- The `completionsignal_enforcement_test.go` change moves the audited key with its one `Errorf` return at the same count, so no check is loosened.
- The `Root-Cause:` trailer names the defect the diff removes, and the claim that the kept directory is swept after the resume holds through the set-aside.
- The doc changes carry no tooling names and follow the package-doc and comment conventions.
