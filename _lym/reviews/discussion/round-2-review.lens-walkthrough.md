```yaml
lens: walkthrough
outcome: reported
```

## Walkthrough lens: one concrete case per decision

**Cases checked**

- **D1** (rules stay in their own package): `planReconcile` stays in `reedengine` with its table. Purpose met.
- **D2, shell-window fix**: `TestEnsureShellWindow` drives `OpenWindow` and `AttachArgv` with the existing scripts and asserts the `rename-window`, `move-window` and pin calls. Purpose met.
- **D2, `pruneWindowGroups`**: it is already a pure function of state and makes no tmux call. Family 1's sequence test pins nothing for it. Purpose holds, but the candidate is mislabelled (F7).
- **D2, strand-window target**: tracing the marker fallback through the family-2 test built only from `windowtarget_test.go`'s answers. Purpose not met (F2).
- **D2, generation classification**: `up` after a server rebirth reads the recorded session. The existing tier0 answers do reach these reads, so the Open risk can be settled now (F4).
- **D2, dead-holder reclaim**: an add whose holder's pane is absent. The record names the wrong function, and tier0 answers reach only the failed-listing branch. Purpose not met (F1).
- **D2, `shellOptionArgvs` and `statusFormatPinArgvs`**: reached at tier0 by `TestPinGeometryOptionsLocked`, `bar_test.go` and `bindingsplan_oplock_test.go`. Purpose met.
- **D2, closing tmuxrec claim**: a `session-start-stop` replay through `up` and `add`. The claim is false (F6).
- **D3** (tented refusal table, placement mode): tables over values. Purpose met.
- **D4** (debug-log prune registering its key after the first boot): `KillOnCleanup` runs `start-server` on an already running server, which the pattern doc endorses. Purpose met.
- **D4/D6** (`deferHubRelease` with no `os.Chdir`): in the kept tier3 test, `t.Chdir` is registered after `deferHubRelease`, so its restore runs first (cleanups run in reverse order). Purpose met.
- **D5** (serial process-global tests): `ensuresession` sets `t.Setenv(scrubProbeEnv)` and calls `logcapture.CaptureVerbose`. D5's rule is generic and covers both. Held.
- **D6, tier1 window flow**: `placewindowchild`'s `logcapture.Capture` under a parallel flow is not in D6's serial list. Purpose not met (F5).
- **D6, rewrite refusal**: one sibling under one name, where the original has two rewrite classes. Purpose partly met (F8).
- **D6, Recovery orphan session**: only one of four subtests has a destination. Purpose not met (F3).
- **D6, teardown sibling**: `DownInOneWorktreeLeavesSiblingSessionAlive` has a loosely stated destination (F9).
- **D7** (`TestStatus_ReportsRetiringPerStrand` deleted for the CLI flow): the flow cannot deterministically see `retiring: true` (F10).
- **D8** (after run with `lym gate test --no-carry --tier 2 ./internal/reedcli -- -count=1`): it names one package, so the tmux-tier refusal does not apply. The `tier_runs` proof matches. Purpose met.

## Findings

**F1 — MEDIUM, design, `_lym/discussion/decision-record.md#D2` (dead-holder bullet; also Open risks)**
D2 places the dead-holder name reclaim "inside `strandNameLocked`". That function only numbers a role or refuses a held explicit name. The reclaim lives in `reclaimDeadNameLocked`, called from `AddStrand`. Its decision reads the strand and window pane listing, engine liveness and pane age. The only tier0 test that reaches it, `TestAddStrand_FailedHolderListingIsTheAddsErrorAndTheHolderStays`, covers the failed-listing branch only. The absent, shell-only, live, hidden, paused and with-child rows exist only in a tier2 test. So family 1's tier0 test, built from existing answers, cannot pin the reclaim's calls.
- Evidence: `internal/reedengine/strand.go:231-258`, `:272-307`, `:672`; `internal/reedengine/strand_test.go:676`; `internal/reedengine/strand_integration_test.go:248`.
- Fix: name `reclaimDeadNameLocked`. Record that tier0 reaches only the failed-listing branch. Choose the pin: the kept tier2 subtest asserts the calls, or the extraction is dropped.

**F2 — MEDIUM, design, `_lym/discussion/decision-record.md#D2` (strand-window target; also Open risks)**
D2 builds each sequence test "only from answers today's tier0 `fakeTmux` tests of the candidate's file already script". `windowtarget_test.go` scripts nothing and asserts zero calls. The fake's derived session listing places every recorded pane in `@0`, so `shellWindow` returns after `list-panes -s` and never issues the marker `list-windows`. That branch is scripted only in the tier2 `windowtarget_integration_test.go`. So family 2's test cannot pin the marker fallback's calls without new answers, and the Open risks line leaves this candidate out.
- Evidence: `internal/reedengine/windowtarget_test.go:12-30`; `internal/reedengine/windowtarget.go:38-61`; `internal/reedengine/faketmux_test.go:44-46`; `internal/reedengine/windowtarget_integration_test.go:130-135`.

**F3 — MEDIUM, design, `_lym/discussion/decision-record.md#D6` (Recovery)**
Recovery names only one subtest of `TestSmokeOrphanSession`: the one where remove never kills a sibling's panes. The other three get no destination:
- `DiagnosticVerbsNameTheOrphanSessionRatherThanPointingAtResume`: resume's refusal must leave no second session on the shared server.
- `DownReportsTheSessionItAbandons`: guards against down reporting ok, deleting `reed.json` and leaving the session running with nothing on disk to name it.
- `TheNamedRemedyClearsTheRefusal`.

The acceptance criterion keeps only D6 flows, so these are deleted without a decision. At least the first two meet D7's critical definition: lost record, or a stray session on the shared server.
- Evidence: `internal/reedcli/smoke_staterecovery_test.go:197`, and the subtests at file lines 248, 298 and 318 (comments 243–318).

**F4 — MEDIUM, design, `_lym/discussion/decision-record.md#Open risks` (deferred research)**
The Open risk calls it unverified whether today's tier0 answers reach the generation classification's reads, and hands Plan a halt. The fact is in the code now:
- `answerGenerations` scripts `list-sessions` and the `display-message` probe.
- `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` drives `adoptPaneGenerationLocked`, which reaches `classifyRecordedSessionLocked`'s two reads.
- The state-load rows in `spawn_test.go` script the own session.

Those reach the absent and unidentifiable verdicts. They do not reach a live-foreign verdict through `up` after a rebirth, which is the path D2's family-4 pin names.
- Evidence: `internal/reedengine/generation_test.go:137-155`, `:163-186`; `internal/reedengine/generation.go:201-217`; `internal/reedengine/spawn_test.go:118`.

**F5 — MEDIUM, design, `_lym/discussion/decision-record.md#D6` (serial process-global list)**
D6's colon list of serial-test state leaves out the logger capture in `placewindowchild_integration_test.go`. `logcapture.Capture` points the process-global logger at a buffer and restores the default output and verbosity on cleanup. Folded into the parallel tier1 window flow, it would capture sibling subtests' lines and reset the logger under them.
- Evidence: `internal/reedcli/placewindowchild_integration_test.go:128`; `internal/testkit/logcapture/logcapture.go:42-53`.

**F6 — LOW, consistency, `_lym/discussion/decision-record.md#D2` (closing rationale)**
D2 says the tmuxrec replays "pin no extraction above". The scenarios' `StartSession` runs up and add. Every recording holds the shell-window fix's `rename-window` and the strands-marker `list-windows`, and the replay refuses any unrecorded call. So the replays do pin the shell-window fix and window-target calls on that path.
- Evidence: `internal/testkit/tmuxrec/testdata/*.json`; `internal/testkit/tmuxrec/tmuxrec.go:399-428`; `internal/reedengine/spawn.go:322`.

**F7 — LOW, consistency, `_lym/discussion/decision-record.md#D2` (`pruneWindowGroups` bullet)**
`pruneWindowGroups` is already a pure function of `*ReedState` and issues no tmux call. Pulling it out changes nothing, and family 1's sequence test pins nothing for it. It needs only a table row, as D2 already says of the argv functions.
- Evidence: `internal/reedengine/ownwindow.go:337-350`.

**F8 — LOW, design, `_lym/discussion/decision-record.md#D6` (refusal subtest)**
The refusal subtest boots "a sibling worktree under such a name". The original test runs one row per rewrite class, dot and backslash, and its comment says "a single case cannot stand in for all of them". D6 does not say whether the backslash class is kept for this critical fault.
- Evidence: `internal/reedcli/smoke_lifecycle_test.go:301-303`, `:345-346`.

**F9 — LOW, consistency, `_lym/discussion/decision-record.md#D7` (critical list)**
`DownInOneWorktreeLeavesSiblingSessionAlive` meets D7's own reading of run state: it guards against a down killing another worktree's session. D7's critical list omits it, and D6 folds it only as "down and teardown". The engine test `TestDown_EndsTheServerOnlyWhenNoSessionRemainsAndWritesTheStop` checks only that the sibling session is alive. It does not check the sibling's pane subtree or its backing server pid, which the CLI subtest asserts.
- Evidence: `internal/reedcli/smoke_teardown_test.go:125-160`; `internal/reedengine/lifecycle_integration_test.go:179-201`.

**F10 — LOW, consistency, `_lym/discussion/decision-record.md#D7` (first bullet)**
D7 deletes `TestStatus_ReportsRetiringPerStrand` because "D6's CLI lifecycle flow asserts" the retiring key. No reedcli tier2 test asserts `retiring` today. In a real flow, `retiring: true` holds only between `MarkRetiring` and the detached child's removal, so the flow can deterministically observe only `false`.
- Evidence: a grep for "retiring" across reedcli tests outside `removedetach_test.go` found nothing; `internal/reedcli/removedetach_test.go:183-213`.

## Tool calls

1. Read `internal/reedengine/spawn_test.go:100-125` and `internal/reedengine/lifecycle_integration_test.go:174-218`. My context did not show whether tier0 state loads reach the generation reads, or what the engine Down test asserts about a sibling.

No throwaway repository was created.
