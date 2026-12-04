---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmattempt_integration_linux_test.go:338
    summary: No test reaches the toolchainCrash call site in runFarmAttempt, so the farm attempt's turn to no-verdict and its record's Host and ToolchainCrash are unpinned, while TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode is a narrow per-helper test the broad attempt-row table could hold.
    fix: "In runAttemptRows (internal/gatecli/farmattempt_integration_linux_test.go), run by TestFarmFlowsOnOneLiveFarm's FarmAttempt subtest, add a row named like \"a Go toolchain crash is no verdict and names the machine\" whose prepare sets c.command(`printf 'unexpected fault address 0x0\\nfatal error: fault\\ncmd/compile/internal/gc.dumpLinkerObj(...)\\n'; exit 1`) and whose check calls checkNoVerdict(t, got, stderr, c.rig.machine, \"a Go toolchain program crashed\") and then fails when !got.record.ToolchainCrash. Then delete TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode from internal/gatecli/farmattempt_test.go, keeping TestToolchainCrash. Unverified: that the new row fails once the call site at farmattempt.go:597-600 is removed; reasoning says the record then stays failed, not no-verdict, so checkNoVerdict fails, but run the row with the call site removed once to see it fail. checkNoVerdict also asserts len(got.failures) == 0; the printf lines are no go-json events, so the counter adds no failure for them."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go:663
    summary: toolchainCrash matches a fault marker and a toolchain frame anywhere in the whole tier log, so a test binary's own fatal signal outside any test plus another package's output quoting a cmd/compile path reads as a toolchain crash, contrary to the doc's claim that the marker sits beside the frame.
    fix: "In toolchainCrash, scope the frame check to the fault's own trace: for each goFaultMarkers marker found at index i in log, take the text from i to the next line that opens a go build package header (a line starting with \"# \") or a go test package result (a line starting with \"FAIL\\t\" or \"ok  \"), or to the end of the log, and return the marker only when that span holds one of toolchainFrames. Add a TestToolchainCrash row whose log holds a test binary's \"[signal SIGSEGV\" trace, then a \"FAIL\\texample.com/m/a\" line, then another package's passing output quoting \"cmd/compile/internal/gc.Main(...)\", with want \"\". Keep the doc comment's \"beside\" once the code checks it."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go:683
    summary: markToolchainCrash leaves the run's Discovered, Passed, Failed, Skipped counts and Launches on a no-verdict record, while noVerdictResult documents a no-verdict record as holding no test count, so the two no-verdict paths write different record shapes.
    fix: "In markToolchainCrash, after setting Outcome, clear the counts the record took from the run: set farm.record.Discovered, Passed, Failed and Skipped to 0 and farm.record.Launches to nil, matching the no-verdict record noVerdictResult builds. Assert those zeros in the test row F1 adds or, if F1 is not taken, in TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode with a farm record that starts with non-zero Discovered and Passed."
---

### [MEDIUM] The farm attempt's toolchain-crash path is untested end to end

**Location:** `internal/gatecli/farmattempt_integration_linux_test.go:338`

**Issue:** Removing the `if marker := toolchainCrash(farm)` block at `internal/gatecli/farmattempt.go:597-600` passes every test.
That block is what turns a farm toolchain fault into a no-verdict record whose `Host` names the faulting machine, which is the board entry's last two asks.
`TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode` (`internal/gatecli/farmattempt_test.go:150`) calls only the helper and never reaches `record.Host`.
`runAttemptRows`, run by `TestFarmFlowsOnOneLiveFarm` (`internal/gatecli/farmrun_integration_linux_test.go:668`), already holds one row per no-verdict outcome of `runFarmAttempt`, each checked by `checkNoVerdict` for the no-verdict line, outcome, exit code and `Host`.

### [LOW] The crash classifier matches marker and frame anywhere in the tier log

**Location:** `internal/gatecli/farmattempt.go:663`

**Issue:** `toolchainCrash` checks the whole log for any toolchain frame, then for any fault marker (`farmattempt.go:667-673`).
A test binary that dies of a fatal signal outside a test leaves `Failed` at 0 and `record.Failures` empty, since `testFailures` drops package-level failures (`internal/gatecli/tierrun.go:607`).
With another package's output quoting a `cmd/compile/internal/` path, the run reads as a toolchain crash.
The verdict still comes from the local rerun, so no failing code passes, but the farm attempt is wasted and a false `toolchain_crash` is charged to that host, the figure the report column exists to make trustworthy.

### [LOW] The two no-verdict paths write different record shapes

**Location:** `internal/gatecli/farmattempt.go:683`

**Issue:** `noVerdictResult` (`farmattempt.go:694-714`) builds a no-verdict record with no test count, and its doc says so.
`markToolchainCrash` keeps the counts and `Launches` `finishTierRun` set (`internal/gatecli/tierrun.go:471-472`).
No reader acts on them today, since every outcome reader skips no-verdict records first, but a record of one outcome now has two shapes.

## Rejected

- Scope: the goal point "Check septim: memory, the Go toolchain and the build cache" (lens:code-scope, LOW decision) is an operation on a machine that no diff can carry, and the change description names it as left to that machine's operator; it is no gap in the diff and needs no parent ruling.
- Merge danger (handler): the new `toolchain_crash` record key is `omitempty` and records are read tolerantly, so a revert leaves every record readable by either binary; the `two-way` door holds, and `gate` covers what the diff can break.
- Scope of the retry (handler): the board entry allows a retry "on another machine where one is available"; the rerun on this machine, through the existing no-verdict rerun path, is that retry, and the farm line and record report the fault as infrastructure.
