```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry. The decision record has no `Added after Discussion` entries.

**Decisions (goal points of the board entry under `## Goal`):**
- **G1a.** Check whether `internal/gatecli` is over its budget on an idle host, and cut its tests if it is.
  - Built by no code change, which is correct, since the package is under budget.
  - The change description reports an idle-host measurement and states that no cut is needed (`_lym/landing/summary.md`, "On an idle host…").
  - No scope finding. The handler owns whether that evidence holds.
- **G1b.** Make the per-package budget tolerant of host load.
  - Built by C1–C6.
- **G2a.** Decide whether `lym gate test` reruns a crashed shared build on every hub.
  - Decided "yes" in the change description ("Decision: every hub reruns a crashed shared build").
  - The commit `61e3555ba` carries out that decision.
- **G2b.** If yes, add the rerun to `runBuild` and a line to the shared-build entry in `pattern/PATTERN-gate-slot.md`.
  - Built by C8–C11.

**Changes:**
- **C1** — `internal/gatecli/hostload.go` (`probeHostLoad`, `parseCPUTimes`, `busyShare`, `loadedHostBusyShare`) and `hostload_test.go`. Traces to G1b.
- **C2** — `internal/gatecli/budget.go`: the `measurement.hostBusy` field, the `rerun-loaded` branch of `judgeBudget`, `noticeLine`, the probes in `budgetRerun`, and `hostBusyShare`. Also `budget_test.go`. Traces to G1b.
- **C3** — `internal/gateslot/budgetrecord.go`: `BudgetNoticeRerunLoaded`, `HostBusyShare`, and the field comments. Forced by C2.
- **C4** — `internal/gatecli/run.go`: `budgetUnconfirmed` now counts `rerun-loaded`, and its comment changes. Traces to G1b ("refuse a measurement taken on a loaded host"); the pass is not carried.
- **C5** — `internal/gatecli/cli.go` and `rungate.go`: the `hostLoad` field and its wiring. Forced by C2.
- **C6** — `internal/gatecli/doc.go:588` (the new line about a re-run on this machine) and `pattern/PATTERN-test-speed.md` (the new bullet). Forced by C2, as doc and rule document.
- **C7** — `internal/gatecli/doc.go:583-584`: the two sentences "A follow-up run the farm cannot start … gives the lease up. So does one that ends with no verdict on the farm." are merged into one, with no change in meaning. Traces to no goal point and is not forced by a traced change. The behaviour it describes is untouched.
- **C8** — `internal/gatecli/build.go`: `runBuild` is split into `attemptBuild`, `recordBuild`, `rerunCrashedBuild` and `buildCrash`. Traces to G2b.
- **C9** — `internal/gatecli/build.go:136`: `exitCodeOf` becomes `gaterun.TierExitCode`. Forced by C8: a shell that dies directly of SIGABRT read as 1 under `exitCodeOf`, so `crashSignalOf` would never see a crash and the rerun G2b asks for would not fire.
- **C10** — `internal/gatecli/tierrun_test.go`: `TestRunBuildTimeout` is renamed `TestRunBuild` and gains crash rows. Forced by C8.
- **C11** — `pattern/PATTERN-gate-slot.md` (the shared-build line) and `internal/gatecli/doc.go:96` ("The shared build gets the same one rerun…"). The pattern line traces to G2b explicitly; the doc line is forced by C8.

**Findings:**
1. **NIT, scope** — `internal/gatecli/doc.go:583`.
   - Summary: the diff rewords the farm follow-up sentences (two sentences become one, with the same meaning). No goal point asks for this and no traced change forces it, since the lines describe behaviour the diff leaves alone.
   - Evidence: `.lym/burler/review-3676414715/diff/001-internal-gatecli.diff:371-373`.
   - Fix: restore the two original sentences.

No goal point is left unbuilt. No `Pattern-Departure:` trailer is present in either commit of the range.

Tool calls: none.

No throwaway repositories created.
