```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes in `internal/gatecli` against concrete inputs.

**Cases run**
- `runBuild`, first attempt refused (shell not started, or memory-cap kill at start): it returns before `e.buildDone = true`, so the build stays undone and the refusal is returned. Correct.
- `runBuild`, first attempt exits 0: no rerun, one summary line, ok. Correct.
- `runBuild`, first attempt exits 2 (compile error): `crashSignalOf(2)` returns "" (Signal(-126) is not in the map). No rerun; a failed run and a blocked tier are recorded. Correct.
- `runBuild`, first attempt times out: exit is forced to 1 and `timedOut` is true, so there is no rerun. Correct.
- `runBuild`, first attempt exits 134 and the call's ctx is already cancelled: the `e.ctx.Err() == nil` guard skips the rerun, and the build is reported failed with exit 134. Correct.
- `runBuild`, first attempt exits 134 and ctx is cancelled during the delay: the select falls through with the first attempt kept. Its summary line prints, and the tier is blocked with 134 and `halt` set by `reportBlocked`. Correct.
- `runBuild`, exit 134 and the rerun exits 0: the first record stays on file with outcome failed and `Rerun` false. The rerun record has `Rerun` true and its log opens with the announcement. One summary line, ok. Correct.
- `runBuild`, exit 134 and the rerun exits 134: the rerun's summary line prints, `buildFailure` names the rerun's log, and the tier is blocked by that log. Correct.
- `runBuild`, exit 134 and the rerun is refused: `buildDone` is reset to false and the refusal returned. `report` halts the call on any refusal, so the "next tier runs it" in the doc is never reached. That sentence is older than this diff, so no finding. The first attempt's failed record stays on disk with no summary line. Every build-record reader (`report.go:254`, `detachwait.go:107,123`, `chooser.go:325`) either skips build records or only counts them, so nothing misreads it. Correct.
- `runBuildOnce`, preface nil vs non-nil: `bytes.NewBuffer(slices.Clone(nil))` gives an empty buffer and `Rerun` false; a non-nil preface opens the log and sets `Rerun`. Correct.
- `runBuildOnce`, switch from `exitCodeOf` to `gaterun.TierExitCode`: a shell that execs its single command, which then dies of SIGABRT, now reads as 134 instead of 1. SIGKILL from a timeout or a memory-cap kill still reads as 1. `gatecore.TimedOut` only needs a non-zero exit, so it is unaffected. Correct.
- `crashSignalOf` at the boundaries: 0, 1 and 255 give "", 134 gives SIGABRT, 139 gives SIGSEGV. Correct.
- `runnerCrash` in `tierrun.go`: same mapping as before, through `crashSignalOf`. Correct.
- `buildFailedRun` on a rerun log that opens with the preface: when the output is short, the announcement line shows among the report's unparsed lines. That is informative, not wrong. Correct.
- `noTestRanReason(project, terms, 134)` names SIGABRT; `noTestRanReason(..., 1)` keeps the old text. Correct.
- `TestGateRedFirst_Dotnet` crash check, build crashed twice: blocked tier with code 134, `FindRunnerCrash` finds nothing, `noTestRan` is set, the reason says "as its toolchain crashed", and the `Fatalf` fires. Correct.
- `TestGateRedFirst_Dotnet` crash check, tier run (`dotnet test`) crashed in its run and its rerun: not handled. See the finding.

**Findings**

1. **MEDIUM, design**, `internal/gatecli/redfirstdotnet_integration_test.go:106`
   - **Summary:** The crash check only recognises a toolchain crash in the shared build, not a crash in the tier run after a good build. Such a crash still fails the test as a wrong red-first verdict ("want exit 0"), which the board entry's Idea asks to tell apart.
   - **Evidence:** When the tier run crashes in its run and its rerun, the call closes with `gateslot.RunnerCrashLine` (`internal/gateslot/runlog.go:418`). `judgeDotnetRedFirst` then finds it through `FindRunnerCrash` and sets `noTestRan` false (`internal/gatecli/redfirstdotnet.go:347-349`). So `noTestRanReason` is never reached, and the envelope is `redFirstVerdictExit`'s "the tiers exited 134 … judged none of" (`internal/gatecli/redfirst.go:301`). That text lacks "as its toolchain crashed", so the check at line 106 misses it and line 110 reports a wrong verdict.
   - **Fix:** Also recognise the runner-crash closing line in the captured output, or the unjudged envelope with a crash exit, as a toolchain crash.

Tool calls:
1. Read `FindRunnerCrash`, `gatecore.TimedOut` and `redFirstVerdictExit`, which the manifest lacked, to follow the red-first verdict path for a crashed tier run and the timeout facts for exit 134.
2. Searched for every reader of `RunRecord.Build` beyond the manifest, to check that the failed first-build record left on file misleads none of them.

I created no throwaway repositories.
