```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff moves, merges or drops, name the test that still pins it.

**Behaviour → test that pins it**

gatecli:
- **Attempt cancelled after the tree is sent → no verdict.** `TestRunFarmAttempt`, row "the call was cancelled" (farmattempt_integration_linux_test.go:208). Pinned.
- **Server drain refusal after the tree is sent, or before the run, → fallback with no record.** No row. `TestFarmListenerStartsOnceAndDrains` (farmrun:451) pins only a lease refused while draining. Not critical: a fallback runs the tier locally. No finding.
- **Passing farm run recorded with the farm's host.** `TestFarmRunMatchesLocal` (farmrun:~880, record.Host == rig.machine) and `TestFarmRunCancelsAStalledClientAndCarriesAPass` (farmrun:~395). Pinned.
- **Farm run's `TransferSec`, and `WallSec` covering transfer plus run, recorded.** None. farmattempt.go:354 sets `TransferSec`, and no test reads it now. Not critical (a timing field). No finding.
- **Failing farm test counted with its first line.** `TestFarmRunMatchesLocal` holds farm Failures equal to local (farmrun:904–905) and the "got 1; want 2" line in the local log. Line parsing is pinned in gateslot/runlog_test.go. Pinned.
- **Low free space → no verdict, then a local rerun.** `TestRunFarmFallsBackAndRerunsLocally`, row "low free space" (farmroute:99). Pinned.
- **Refused lease ("busy: ") → local fallback.** None. Not critical. No finding.
- **Unsendable tree → fallback.** `TestRunFarmAttempt`, row "send the worktree to the farm" (farmattempt:221). The local rerun after a fallback is pinned by the "no farm up" row. Pinned.
- **Shortage only on the farm → local rerun passes.** The double-shortage row pins the rerun path (farmroute:~104). The rerun-pass outcome is pinned by the "low free space" row. Pinned.
- **Pass carried on an unchanged committed tree.** `TestFarmRunCancelsAStalledClientAndCarriesAPass` (farmrun:~392–396). Pinned, and its assertion is now tighter (Outcome == "passed").
- **Stalled client cancelled; a run beside it keeps its output.** Same test (farmrun:~380–389). Pinned. The fixture commit runs before the farm starts and touches neither lease run.
- **Farm status: holder, expected seconds, held slot, both waits.** `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason` (farmrun:~542–577). Pinned. The expected value changed 9 → 100, matching the lease it requests.
- **Wait moves to this machine when the local slot frees.** Same test (farmrun:~583–592). Pinned.
- **Down reason after the farm is killed.** Same test (farmrun:~593–599). Pinned.
- **A queued call runs on the farm once the farm lease is released.** No longer in the status test. Queue grants are reached by `TestFarmListenerStartsOnceAndDrains`, which runs 4 concurrent calls (farmrun:~410). No finding.
- **A module in the caller's cache is sent to the farm.** `TestUses/AModuleTheCallerLacksIsDownloadedAndSent` sends from the caller's cache after the download (farmmodules:~141–155). Pinned.

loomcli:
- **Watchdog spawned on start.** `TestSmokeBootstrapLifecycle`, strand step (smoke_test.go:479). Pinned.
- **Start leaves no "loom-operator" strand.** `TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps` (smoke_driverstrand_test.go:~222). Pinned.
- **Start with `$TMUX` naming reed's server attaches no client and returns an ok envelope.** Same test, second bootstrap (smoke_driverstrand_test.go:~224–247). Pinned.
- **Standalone `loom run` advances the machine, and a producer failure is recorded on the same row.** The spawned driver in the lifecycle test reaches it, and `shedengine` `TestRun_ProducerError` (run_routing_test.go:295) pins the row attribution. No finding.
- **Read-gate refusal of a poisoned status file names "invalid state" in the driver log.** `TestSmokeBootstrapLifecycle`, died-driver step (smoke_test.go:622). Pinned.
- **Read-gate refusal leaves the status file untouched (no persist).** None. The dropped `TestSmokeRunStandalone` subtest compared the status file byte for byte (old smoke_test.go:408–414). The died-driver step does not check it, and no shedengine test drives an invalid state (grep of internal/shedengine/*_test.go for "invalid state" found nothing). Finding 1.
- **Wrong-parent seed refusal names its way forward.** `TestLoomPreBootstrapPair/wrong-parent seed` (smoke_prebootstrap_integration_test.go:302–340) checks the rm and re-seed text. Pinned.
- **Following that way forward leads `step` to dispatch Preflight.** None. Not critical: a wrong way forward strands an operator but lands no wrong code. No finding.

**Findings**

1. **MEDIUM**, class `design`, at `internal/loomcli/smoke_test.go:600-635` (the died-driver step of `TestSmokeBootstrapLifecycle`).
   - **What:** Dropping `TestSmokeRunStandalone` removes the only assertion that a read-gate refusal never persists over the status file. No surviving test catches a break that overwrites the run's status record. There is no `Loosened-Check:` trailer.
   - **Evidence:** the removed check is at diff 002 lines 408–414. The died-driver step checks only the log (smoke_test.go:622–625). The read gate is `internal/shedengine/run.go:211-219`.
   - **Fix:** in the died-driver step, after `readDriverLogContaining(loc, "invalid state")` returns, read the status file and assert its `state` is still "poisoned".

Tool calls: none. Every check used what the inherited context already held.
