```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function or branch the diff adds or changes, I ran one concrete case by hand.

**Functions and branches, the case I ran, and whether it is correct**

- **`toolchainCrash`, the issue's compiler fault** (`farmattempt.go:663`). Input: exit 1, `Failed` 0, and a log holding `unexpected fault address` plus `cmd/internal/obj` and `cmd/compile/internal/gc` frames. It returns `"unexpected fault address"`. Correct.
- **`toolchainCrash`, zero `tierResult`.** `ExitCode` is 0, so it returns `""`. Correct.
- **`toolchainCrash`, a run that timed out or has `Failed > 0`.** Both return `""`. Correct.
- **`toolchainCrash`, a farm build step whose compiler crashes.** The build runs in the same farm run, and the farm never sets `buildFailed`, so the failure reaches the guard as exit ≠0 with no failed test. It is detected. Correct.
- **`toolchainCrash`, fault line and toolchain frame from different packages of one tier.** Input: one test binary dies of a fatal `[signal SIGSEGV` in a goroutine outside any test, and the output of another test that passes quotes a `cmd/compile/internal/` path, for example a captured `go build` trace.
  - The package-level fail of the crashed binary has an empty `test`, so `testFailures` drops it (`tierrun.go:607`). `record.Failures` stays empty and `Failed` stays 0.
  - Both substring checks scan the whole log (`farmattempt.go:667-673`).
  - It returns `"[signal SIGSEGV"`. That is wrong: a fault of the code under test reads as a toolchain crash. The impact is bounded, since the tier reruns locally and that rerun is judged. See finding 1.
- **`toolchainCrash`, a real build error next to a toolchain crash in another package.** It is marked no-verdict. The local rerun then reports the real build error, so the verdict stays correct.
- **`markToolchainCrash`, run on the result of `finishTierRun`.**
  - It sets the line, stderr, log, `causes`, `noVerdict`, `Outcome`, `ToolchainCrash`, and keeps exit code 1.
  - `causes` keeps earlier entries, such as a stray-file line, where `noVerdictResult` sets `causes` to the line alone. No reader acts on it, because a no-verdict farm result is never reported, only recorded and rerun.
  - The record keeps `Discovered`, `Passed`, `Skipped` and `Launches`. `noVerdictResult` documents a no-verdict record as holding no test count. See finding 2.
- **`markToolchainCrash`, empty machine.** `answer.Machine` comes from the farm's hello (`farmlisten/accept.go:209`) and is set on `Host` at line 602. The line and `Host` therefore name the same machine. Correct.
- **Call site, `runFarmAttempt` (`farmattempt.go:597`).**
  - It is reached for every finished result that is not already no-verdict.
  - Low free space and a farm refusal take the earlier no-verdict branch. A crash during low free space is therefore labelled as low space, which is acceptable.
  - In `runFarm`, `farmRerunCause` returns `"had no verdict on the farm"` with an empty signal and `pressured` false. The farm record is written once with `ToolchainCrash`, then `rerunAfterFarm` runs. There is no double count and no record is lost. Correct.
- **Budget re-run on the farm that crashes the toolchain.** `budgetRerunVoid` returns `"it had no verdict"`. Correct.
- **Cancelled call after the crash.** It goes through `e.report` as other no-verdict results do. Correct.
- **`runReport`.**
  - A no-verdict record with `ToolchainCrash` increments both counters.
  - An older record without the key decodes `ToolchainCrash` as false, so it counts only in `no_verdict_runs`.
  - A record cannot carry `ToolchainCrash` without being no-verdict.
  - Correct.

**Findings**

1. **Severity LOW, class `design`, location `internal/gatecli/farmattempt.go:663-677` (`toolchainCrash`).**
   - Summary: the fault marker and the toolchain frame are each matched anywhere in the whole tier log, not next to each other. A test binary's own fatal signal outside any test (`Failed` 0, with package-level failures dropped from `record.Failures` at `tierrun.go:607`), together with any other output quoting a `cmd/compile/internal/`-style path, reads as a toolchain crash.
   - Effect: a wasted farm attempt and a false `toolchain_crash` charged to that farm host. The local rerun still judges the code.
   - The doc comment's word "beside" claims more than the code checks.
   - Evidence: `farmattempt.go:667-673` and `tierrun.go:604-616`.
2. **Severity LOW, class `consistency`, location `internal/gatecli/farmattempt.go:683-692` (`markToolchainCrash`).**
   - Summary: the no-verdict record keeps the run's `Discovered`, `Passed`, `Skipped` and `Launches` counts. It also keeps earlier `causes`. `noVerdictResult` produces a no-verdict record with no test counts (`farmattempt.go:695-713`), so the two paths disagree.
   - I found no current reader of those counts on a no-verdict record: `runReport` skips them, and a grep for readers of `.Passed` and `.Discovered` found none in gate records.
   - Evidence: `farmattempt.go:705-709` and `tierrun.go:471`.

**Tool calls**

- One grep of `farmserve`/`farmlisten` for where `Machine` is set, and of `internal` for readers of `.Passed`/`.Discovered`. My context lacked where `answer.Machine` comes from and whether any reader of a no-verdict record uses its test counts.

I created no throwaway repository.
