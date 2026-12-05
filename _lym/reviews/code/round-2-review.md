---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: LOW
    class: design
    location: internal/orchcli/accountrenew_test.go#TestMoveAccountVerb_LeavesTheOrchAloneWhileTheStartingProcessStillRuns
    summary: No test drives the move verb's own path that relaunches, so a RunE that ignored --on-failed-check, inverted its mapping onto moveAccount's always, or refused every move would pass every test; the in-pane hand-off then leaves the orch unmoved or moves a passing orch with no test failing
    fix: "Turn TestMoveAccountVerb_LeavesTheOrchAloneWhileTheStartingProcessStillRuns in internal/orchcli/accountrenew_test.go into a table-driven TestMoveAccountVerb with two rows, both on the same harness (newStartHarness with a live orch strand g1, saveSeedState, fakeRenewal(h, movedRenewal, nil)) and both run through clihelp.Execute(h.cli.moveAccountCmd(), &out, args). Row one keeps the current case: args --after-pid os.Getpid() and --on-failed-check, want a non-zero exit whose output holds \"still runs\", no renewal, no start spec, nothing removed, no spawn. Row two passes --after-pid 0 and --on-failed-check: want exit 0, renewals equal to []renewCall{{guid: \"g1\"}} (always false, the failed-check rule), one start spec, h.strands.removed equal to [\"g1\"] and h.spawns == 1. The wireCLI closure that passes os.Getpid() and true stays unpinned, since startAccountMove is a no-op under go test and the tmux-tier hosts need a live Claude session. Unverified: that row two fails once RunE passes moveAccount(onFailedCheck) instead of moveAccount(!onFailedCheck); run it against that break once before keeping it."
prior:
  - id: F1
    status: resolved
    answer: moveAccountCmd's RunE now reads proc.IsRunning(afterPID) after awaitExit and relaunches nothing while the starter runs, writing the way forward to the watch log; proc.Detach starts the move in its own session, so once the starter has exited the move is reparented outside the pane's descendant closure and session that killStrandPanes reaps.
  - id: F2
    status: resolved
    answer: proc_windows.go IsAncestor walks a Toolhelp32 snapshot's parent pids from os.Getppid, stopping at pid 0, a missing pid and a repeat; GOOS=windows go vet ./internal/proc ./internal/orchcli passes, and proc/doc.go states the walk.
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: docs/reference/claude-accounts.md now states the in-pane hand-off, the warning, the watch-log destination and the dropped relaunch with its way forward.
  - id: F5
    status: resolved
    answer: StartAccountMove's doc comment again states that the child's output goes to the orch's watch log and that the call is a no-op under go test.
---

### [LOW] The move verb's relaunching path has no test

**Location:** `internal/orchcli/accountrenew_test.go#TestMoveAccountVerb_LeavesTheOrchAloneWhileTheStartingProcessStillRuns`

**Issue:** The round's fix added a tier0 test of the refusal path, driven through `moveAccountCmd` with a live `--after-pid`.
The path that relaunches goes untested through the command: `TestMoveAccount` calls `moveAccount` directly, and the `TestStart_LiveOrchAccountCheck` in-pane rows only count calls to the stubbed `startAccountCheck`.
So nothing pins that `--on-failed-check` reaches `moveAccount` as `always == false`, or that a move whose starter has exited relaunches at all.
One cheap row through the command closes that gap.
The tmux-tier test round 1 proposed needs a live Claude session the repository's smoke hosts skip without, so the fixer's reason for not adding it holds.
The rubric caps a missing-test finding at MEDIUM, and the hand-off decision and the guard are both pinned now, so this is LOW.

## Focus departures

None of the directives was departed from. Verdicts on each:

- `moveAccountCmd` after the wait: the move cannot remove the strand while its starter runs, because the `proc.IsRunning(afterPID)` guard follows `awaitExit`.
  This holds for `lym beam start --all` and for a long-lived `BeamUpWorktree` caller: both leave the orch on its old account with the reason in the watch log, so an orch stays running.
  A zombie starter counts as exited, which is safe: its children were reparented when it exited.
- Windows `IsAncestor` as `callerInPane`: the in-pane bring-up now hands off its check there.
  The detached move uses `CREATE_NEW_PROCESS_GROUP`, and reed's Windows reap walks live `ParentProcessId` links from the pane, so an orphaned move whose starter has exited falls outside that closure.
  The change also turns `IsAncestor` on for its other Windows callers (`runproc` end, `gatecli`'s watchdog and memory-guard exemptions), each of which only skips an ancestor, so no defect.
- Tests: see the finding above. The in-pane rows and the refusal test pin the hand-off and the guard but not the command's relaunching path.
- Docs: `claude-accounts.md` and `StartAccountMove`'s doc comment each state what their readers need.
  The in-pane hand-off belongs to the unexported `startAccountMove` and `checkOrchAccount`, whose comments state it, not to the exported function's outside caller.

## Rejected

- The hand-off warning in `checkOrchAccount` writes the wait as a literal `30s` rather than formatting `moveAccountWaitCap`.
  The conventions entry covers names and paths, not values.
  As a non-BLOCKING issue it cannot be raised in an incremental round.
- The change description's blast radius `orch` leaves out the Windows `IsAncestor` reach into `runproc` and `gatecli`.
  Those effects only skip ancestors, and as a non-BLOCKING issue it cannot be raised in an incremental round.
