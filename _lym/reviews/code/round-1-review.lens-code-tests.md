```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, find the test that would fail if it broke, and flag narrow tests that a broad test could hold.

**Per critical behaviour, the test that pins it**

1. `toolchainCrash` classifies a finished farm run: a compiler or linker fault with no failing test is a crash, while a test binary's own fault, a fault-free internal compiler error, a run with a failing test, a timed-out run and a passing run are not.
   - Pinned by `TestToolchainCrash` (`internal/gatecli/farmattempt_test.go:103`).
   - This guards something critical: a misread failure of the code under test must not be dropped. The test is cheap and pure, its rows are corners of one classifier, and its expected values are literals.
   - Gap: no row covers a fault marker and a toolchain frame that come from different packages of one tier log.
     That is a case of the classifier's own doc text ("beside"), so it is no lens finding; the correctness lens owns it.
2. `runFarmAttempt` reaches `toolchainCrash`, turns the result into no-verdict, and the record carries `Host` = the farm machine and `ToolchainCrash` = true (the call site at `farmattempt.go:597-602`).
   - Pinned by **none**. Removing the `if marker := toolchainCrash(farm)` block would pass every test.
   - It guards against a farm toolchain fault being judged as a failure of the code under test, the run state the board entry asks to fix.
   - The machine named in the record, which the board entry asks for, is also unpinned end to end: `TestMarkToolchainCrash…` passes a literal "septim" and never touches `record.Host`.
3. A no-verdict farm result goes to `farmRerunCause`, which reruns the tier locally.
   - Pinned by the existing `TestFarmRerunCause` row "an attempt with no verdict is rerun" (`farmroute_test.go:167`). The diff relies on that existing path, so no new test is needed.
4. `runReport` counts `toolchain_crashes` per host.
   - Pinned by `TestGateReport` (`report_test.go:234`, `:282`). The expected values are literal row values, so the test is not tautological.
   - The existing `farm` row's `NoVerdictRuns` goes from 1 to 2 because the diff adds a record. That is not a loosened check.
5. A `RunRecord.ToolchainCrash` with `omitempty` round-trips through the record.
   - Pinned by none. This is a single key, so it is no finding.

**Findings**

- **MEDIUM**, class `design`, location `internal/gatecli/farmattempt_test.go:150`, `TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode`.
  - Summary: this is a narrow per-helper test of `markToolchainCrash`. Meanwhile the behaviour that matters, `runFarmAttempt` turning a farm toolchain crash into a no-verdict record whose `Host` names the farm machine and which carries `ToolchainCrash`, has no test that fails if the call site breaks.
  - Fix: fold it into the existing broad flow test `TestFarmFlowsOnOneLiveFarm` (`internal/gatecli/farmrun_integration_linux_test.go:649`), through its `FarmAttempt` rows in `runAttemptRows` (`internal/gatecli/farmattempt_integration_linux_test.go:338-478`).
    That table already holds one row per no-verdict outcome of `runFarmAttempt` ("no result is no verdict", "a farm refusal is no verdict", and the rest), each checked by `checkNoVerdict` (`:308-317`), which asserts `record.Host == machine`.
    - Add a row whose command prints a compiler fault and its frames, then exits 1, for example `printf 'unexpected fault address 0x0\nfatal error: fault\ncmd/compile/internal/gc.dumpLinkerObj(...)\n'; exit 1`.
    - Check it with `noVerdict("a Go toolchain program crashed")` plus `got.record.ToolchainCrash`.
    - Then drop `TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode`.
  - Evidence:
    - The call site at `farmattempt.go:597-602` is reached by no test.
    - `TestMarkToolchainCrash…` at `farmattempt_test.go:150-167` calls only the helper.
    - The row table at `farmattempt_integration_linux_test.go:338-478` has no toolchain-crash row.
  - Note: `checkNoVerdict` also asserts `record.Failed == 0 && len(got.failures) == 0`. `markToolchainCrash` keeps `farm.failures` from the counter, which `noVerdictResult` does not. Adding the row would expose that difference, and the correctness lens owns it.

No throwaway repository was created.

Tool calls:
1. A grep of `runAttemptRows` and the top-level tests in `farmattempt_integration_linux_test.go`, to name the broad test that holds the attempt rows. My context showed only the helper.
2. A grep for the caller of `runAttemptRows`, to find which top-level test runs it. My context lacked it.
3. An awk over `farmrun_integration_linux_test.go`, to get the name of the top-level test enclosing line 668.
