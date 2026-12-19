```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that meet each decision in the round-2 decision record.

**Paths traced, per decision**

- **D2, shell-window fix:** `ensureShellWindowLocked` is called from `attach.go:72`, `paneoptions.go:102`, `spawn.go:322` and `window.go:102`. `TestEnsureShellWindow` (`windoworder_test.go:170`) reaches it through OpenWindow and AttachArgv. Survives.
- **D2, tmuxrec replays:** the replays refuse any call the recording does not hold (`tmuxrec.go:399-427`). The recordings hold `rename-window` and the strands-marker `list-windows`, so session start runs the shell-window fix and the strand-window target. The replays do pin these extractions. Survives, but D2's claim about it is false (finding 3).
- **D2, `pruneWindowGroups`:** called from `replace.go:83`, `resume.go:93` and `strand.go:522`. It makes no tmux call, so the extraction changes no sequence. Survives.
- **D2, strand-window target:** `shellWindow` runs `list-panes -s`, then the marker `list-windows`. The tier0 fake leaves the marker listing unscripted, so it answers empty; only `windowtarget_integration_test.go:130` scripts and asserts it. Holds for the sequence but not under D2's rule that a sequence test uses only answers the candidate's own file scripts (finding 4).
- **D2, generation classification:** reached from `refuseLiveForeignSessionLocked` (`generation.go:249`), from `lifecycle.go:723`, and from the pre-boot check. `answerGenerations` (`generation_test.go:137`) scripts `list-sessions` and `display-message`, and `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` drives the classification through those reads. So the Open risk can be answered for this candidate: the answers do reach its reads. Survives.
- **D2, dead-holder name reclaim:** the reclaim is `reclaimDeadNameLocked` (`strand.go:272`, called at `strand.go:672`), not `strandNameLocked`. Its reads interleave a state write. Breaks (finding 1).
- **D2, `shellOptionArgvs` and `statusFormatPinArgvs`:** `pinGeometryOptionsLocked` (`attach.go:101`, `lifecycle.go:527`) is reached by `TestPinGeometryOptionsLocked`. `bindings.go:292` is reached by `bar_test.go` and `bindingsplan_oplock_test.go`. Survives.
- **D4, reed boot on the shared package server:** tests on `newSharedServerEngine` already boot reed today (lifecycle 3, ownwindow 4, strand 3, windoworder 2, remotecontrol 1). The boot guard pins `destroy-unattached` and `exit-unattached` off on every boot (`tmuxconf.go:75-91`), so no boot can end the shared server. Survives.
- **D4, registering a key after reed's first boot:** `KillOnCleanup` runs `start-server` (`tmuxkit.go:151-167`), which attaches to a server that is already running, and `PATTERN-test-isolation` endorses this. Survives.
- **D4 and D6, `deferHubRelease` without `os.Chdir`** (`smoke_test.go:493-544`): the kept tier3 `TestSmokeClaudeResumeRecallsCodeword` calls `t.Chdir` at `smoke_resume_test.go:209`, after `deferHubRelease` at :207. Cleanups run last-registered first, so the working directory is restored before the release probe. Survives.
- **D6, parallel tier1 window flow and the process-wide logger:** `TestArmWindowVerb_NamesNoScriptForAWorktreeThatDoesNotResolve` (`placewindowchild_integration_test.go:125-130`) runs serially today because it captures the logger. It also resets `logger.SetDurableSinkDir("")` in a cleanup. D6's list of serial state leaves both out. Breaks (finding 2).
- **D5, ensure-session test:** `ensuresession_integration_test.go:86` sets `t.Setenv(scrubProbeEnv)` and :148 captures the logger, both in one test. D5 already sends that test to the serial test whole. Survives.
- **D7, status `retiring` key:** `markAndSpawnDetachedRemove` (`remove.go:92-110`) marks the strand retiring, then spawns a detached remover. A real flow sees `retiring: true` only between those two steps. Breaks D7's premise (finding 5).

**Findings**

1. **MEDIUM, design, `decision-record.md#D2`: the dead-holder reclaim is placed in the wrong function, and its reads interleave a state write.**
   - D2 places the reclaim "inside `strandNameLocked`", but `strandNameLocked` only numbers a name or refuses a held one (`strand.go:231-258`). The reclaim is `reclaimDeadNameLocked` (`strand.go:272-308`, called at :672).
   - Its read chain is: the pane listing (`listStrandAndWindowPanes`), then `restoreRecordBindingsLocked`, which rewrites `st`, then engine liveness (`engineAliveIDSet`). It also reads `paneAge` and the pair-paused flag, which do not come from tmux.
   - At tier0 only the failed-listing branch is reached, by `TestAddStrand_FailedHolderListingIsTheAddsErrorAndTheHolderStays` (`strand_test.go:676`). The dead and live decisions run only at tier2, in `TestAddStrand_ReclaimsADeadHoldersName` (`strand_integration_test.go:248-330`).
   - So family 1's sequence test cannot pin this extraction from today's tier0 answers. That settles the Open risk for this candidate: it is not reached.
   - Fix: name `reclaimDeadNameLocked` as the site. State that the staged split runs around `restoreRecordBindingsLocked`'s write. Record that tier0 answers reach only the failed-listing branch, and say which kept test pins the other branches' calls, such as a family-1 tier2 subtest that records calls via `recordTmuxCalls`.
2. **MEDIUM, design, `decision-record.md#D6`: the parallel tier1 window flow would absorb a test that captures the process-wide logger.**
   - D6's list of process-global state for serial tests names the `t.Setenv` calls and `pauserecord.InstallGate`.
   - It leaves out the logger capture and `logger.SetDurableSinkDir` reset of `TestArmWindowVerb_NamesNoScriptForAWorktreeThatDoesNotResolve` (`placewindowchild_integration_test.go:124-130`). That test's own comment says it is not parallel for that reason.
   - Folded into the parallel window flow, it would read sibling subtests' log lines and reset the sink for them.
   - Fix: add logger output, verbosity and the durable sink directory, set by `logcapture.Capture`/`CaptureVerbose` and `logger.SetDurableSinkDir`, to D6's serial-state list.
3. **LOW, consistency, `decision-record.md#D2` (the rationale's last sentence): D2 says the tmuxrec replays pin no extraction, but they do.**
   - D2 says the replays "pin no extraction above".
   - The replays refuse unrecorded calls (`tmuxrec.go:399-427`), and every recording holds the shell-window fix's `rename-window` and the strands-marker `list-windows` (`testdata/session-*.json`). So the replays pin the shell-window fix and the strand-window target on the session-start path.
   - Fix: say they also pin those two extractions on that path.
4. **LOW, consistency, `decision-record.md#D2`: D2's own answer rule cannot be met for the strand-window target, and Open risks does not say so.**
   - D2 builds each sequence test "only from answers today's tier0 `fakeTmux` tests of the candidate's file already script".
   - The candidate's file, `windowtarget_test.go`, scripts no answer, and its one test asserts zero calls. The marker fallback is scripted only at tier2 (`windowtarget_integration_test.go:130-135`).
   - Open risks names only the generation and reclaim candidates.
   - Fix: state that this candidate's calls come from the fake's default empty answer and the derived `@0` session listing (`faketmux_test.go:45-47`), or list it in Open risks.
5. **LOW, design, `decision-record.md#D7`: the CLI lifecycle flow cannot deterministically show `retiring: true`.**
   - D7 deletes `TestStatus_ReportsRetiringPerStrand` because "D6's CLI lifecycle flow asserts" the retiring key.
   - A real detached remove marks the strand retiring, then spawns a remover that deletes it (`remove.go:92-110`). The flow sees `true` only in a race window; afterwards the strand is gone.
   - Only the deleted tier0 test pins the true and false pair (`removedetach_test.go:183-213`).
   - Fix: keep it as a row of the tier0 tables, or say that the flow asserts only `false`.

Outside my lens: D6's Recovery flow names only the remove subtest of `TestSmokeOrphanSession`. `DownReportsTheSessionItAbandons` (`smoke_staterecovery_test.go`, around :298) guards against down deleting `reed.json` under a live session, and the record gives it no destination.

I created no throwaway repository.

Tool calls:
1. Counted reed boots in the shared-server test files and read `tmuxconf.go:70-100`, to see whether family subtests booting reed on the package server is new.
2. Read the logger-capturing tests in `placewindowchild_integration_test.go` and `ensuresession_integration_test.go`, and grepped the remove-detach wiring, to check the serial-state lists against them.
3. Read the `Retiring` JSON tag and `markAndSpawnDetachedRemove` in `remove.go`, to check whether a real flow can observe `retiring`.
