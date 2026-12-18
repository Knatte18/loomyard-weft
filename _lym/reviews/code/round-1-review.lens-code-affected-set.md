```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each signature, output, helper or behaviour the diff changes, find what reads or describes it and say whether the diff leaves it right.

**Per change: the affected set, and whether it is covered**

1. **`waitFarmStatus` takes a new `paths farmlisten.Paths` argument.** Covered.
   - Every caller is updated: three in `farm_integration_linux_test.go`, seven in `farmrun_integration_linux_test.go` and one in `pair_integration_linux_test.go`.
   - The inline call in `farmmodules_integration_linux_test.go:299` now calls `rig.awaitIdleFarm`, which waits on the same condition.
   - The new `farmlisten` import is the module API that gatecli already uses elsewhere, so PATTERN-network-module holds.
   - Its doc comment leaves out the backstop rerun (see F2).
2. **`awaitState` now delegates to the new `awaitListenerState`, which `awaitProvisioned` also uses.** Covered.
   - `farmProvisionBound` is still used.
   - The 30 s bound stays the same through `farmStatusBound`.
   - The provisioning refusal still fails the test with the farm's `Down` cause.
3. **`awaitFile` now uses `awaitChange`.** Covered: it has the same callers and the same timeout message.
4. **`eventually` callers were split between `eventually` and the new `eventuallyAt`.** Not covered.
   - The new doc line on `eventually` says it suits a state no file change shows.
   - Several remaining callers wait on file contents (F1).
5. **Removed: the `none` launch mode, `helperRoleEnded`, `runnerNeverStartedLine`, `abandonGrace` and `requireFailedStart`.** Covered.
   - A repository-wide grep finds no reference left.
   - The comment on `helperLaunchEnv` and the doc of `helperLaunch` are updated.
   - The `init` registration of the ended role is removed.
   - The helpers the dropped steps used all keep other callers: `holdRun`, `signalPID`, `claimBoundEnv`, `graceEnv`, `expireLease`, `requireEnded`, `runnerPIDOf` and `waitExitOf`.
6. **The file header of `detachfront_integration_test.go`** drops "a runner that never starts". Covered.
7. **The doc comment of `TestGateTest_DotnetBuildStep`** is rewritten to the two steps that remain. Covered.
   - The header of `scopes_integration_test.go` is generic, so it needs no change.
8. **The env-file step of `LiveFlowsOverOneHub` is dropped.**
   - `writeEnvFile` is still used at `test_integration_test.go:1660`.
   - No comment elsewhere refers to the dropped step. Covered.
9. **Rule documents.**
   - PATTERN-daemon-wakeups:216 says "`internal/fswatch` is the one file-event source", and the new waits use `fswatch`. Covered.
   - The fallback line in fswatch's `doc.go` ("The caller then falls back to its poll cadence") fits the 1 s backstop.
   - The directive declares no PATTERN changes, and the diff makes none.
   - The package cost baseline is set at landing (PATTERN-test-speed:343-345), so it needs no file.
10. **Commit messages.**
    - f93d7eb cites "TestPlan's dotnet row"; the test is `TestPlanTierRuns`. The change description already says so (F3).
    - No range commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.

**Findings**

- **F1 — LOW, consistency.**
  - Location: `internal/gatecli/test_integration_test.go:561`, the new doc line on `eventually`, plus the change description's "`eventually` stays for waits no file change shows, such as a process's end".
  - The doc and the summary now limit `eventually` to states no file change shows. Several callers left on the 10 ms sleep loop wait on file contents that a file event would show:
    - `standIn`, the stand-in's tier record, at `test_integration_test.go:505`;
    - the gate's wait record at `test_integration_test.go:1331`;
    - the key's current run at `detachfront_integration_test.go:570`;
    - the stderr-and-log proof line at `farm_integration_linux_test.go:300`;
    - the pair output at `farmrun_integration_linux_test.go:759`;
    - "the run directory is gone" at `farmrun_integration_linux_test.go:1120`.
  - Either move these waits to `eventuallyAt` or `awaitChange`, or reword the doc and the summary.
- **F2 — LOW, consistency.**
  - Location: `_lym/landing/summary.md` (What changed): "runs `lym gate status` again only when the state record or socket changes".
  - `awaitChange` also rereads on every `fileWaitBackstop` tick (`test_integration_test.go:584` and 613-615). So a status wait with no change still starts one `lym gate status` process each second.
  - The doc of `waitFarmStatus` at `farm_integration_linux_test.go:194-195` names only the file changes.
  - Fix: say it reruns on a change or once a second.
- **F3 — NIT, consistency.**
  - Location: commit f93d7eb's message: "TestPlan's dotnet row asserts tier1 running whole".
  - The test is `TestPlanTierRuns` (`tiers_test.go:90`, row at 429-440).
  - The summary already says the commit names it by mistake, and an amend is refused, so nothing needs fixing beyond that disclosure.

Tool calls:
1. Grepped for the removed symbols and read the headers of `scopes_integration_test.go` and `test_integration_test.go`, to check for stale references, which the manifest did not cover.
2. Grepped the pattern files that mention fswatch, checked the cost-baseline location and read the diff stat, for the rule documents that name fswatch.
3. Read the scope and event-source rule of PATTERN-daemon-wakeups and the baseline lines of PATTERN-test-speed, to check rule fit.

I created no throwaway repositories.
