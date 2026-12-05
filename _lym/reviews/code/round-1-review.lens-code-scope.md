```yaml
lens: code-scope
outcome: reported
```

**code-scope lens:** I traced the diff's changes to the Goal points of the decision record. The record has no `Added after Discussion` entries.

**Decisions (Goal points of the board entry):**
- **G1 (Operator decision):** relaunching on the account `beam.account` names, and ending the old orch for it, are accepted. Nothing needs to change for this point.
- **G2 (Operator decision):** a relaunch always ends with an orch running, whoever called it and from where.
- **G3 (Idea):** the relaunch runs where the caller's death cannot stop it (a supervisor or detached process), or it launches the new orch before removing the old strand. The watcher does not exit while a relaunch it belongs to is under way.

**Changes, each mapped to a decision:**
- **C1** — `checkOrchAccount` (`internal/orchcli/moveaccount.go:169-186`), its two call sites in `startOrch` (`internal/orchcli/start.go:709,725`) and the `callerInPane`/`startAccountCheck` seams and wiring (`internal/orchcli/cli.go:160-163,299-300`). Traces to G2 and G3: the in-pane check moves to a detached process.
- **C2** — the `--on-failed-check` flag, `startAccountMove(..., onFailedCheck)` and `moveAccount(always)` (`internal/orchcli/moveaccount.go:29-30,45-72,77,96,106,126,150`). Forced by C1, because the detached move must apply the bring-up's own check rule.
- **C3** — the reworded log and error text ("to its new account" becomes "to its account", `moveaccount.go:68,70`). Forced by C2: the move no longer always goes to a new account.
- **C4** — docs and comments: the beam start help (`internal/beamcli/cli.go:348-349`), `doc.go:48-49`, the moveaccount.go header, the spawn.go header, the `startOrch` doc (`start.go:661`), the move-account `Long` text and the flag help. Forced by C1 and C2.
- **C5** — the test rows and the harness `PanePID` (`internal/orchcli/accountrenew_test.go`). Forced by C1 and C2.

No change lacks a trace, so there are no unrequested-scope findings.

**Decisions, each mapped to the changes that build it:**
- **G1:** none needed. No change alters the account choice or stops the old orch from being ended.
- **G2:** partly built, by C1 and C2. Two callers are left uncovered (findings 1 and 2).
- **G3:** built by C1 and C2 through the detached-process option. The watcher part is met by outcome: `moveAccount` spawns a watcher after its relaunch (`moveaccount.go:162`), so the orch stays watched. No finding.

**Findings:**

1. **BLOCKING · scope**
   - **Location:** `internal/orchcli/moveaccount.go:176-186`, which `startOrch` calls at `internal/orchcli/start.go:709,725`.
   - **Summary:** G2 is not built for a bring-up whose process outlives the worktree's `start.lock`, such as `lym beam start --all` from the prime orch's pane.
   - **How it fails:**
     - The detached move waits at most `moveAccountWaitCap`, 30 seconds (`moveaccount.go:33,111-115`), then blocks only on that worktree's `start.lock`. `beamUp` releases that lock when it returns (`start.go:525-529`).
     - `--all` brings the prime up first (`internal/beamcli/start.go:23-24,51`) and then goes on to bring up every owned beam in the same process. That can exceed 30 seconds, so the move relaunches while the bring-up still runs below the pane.
     - The move is still a child of that bring-up: `startDetached` uses setsid, which leaves the parent pid unchanged (`internal/orchcli/spawn.go:46-57`, `internal/proc/proc_linux.go:348-349`).
     - Its own `RemoveStrand` takes a snapshot of the pane's descendants (`internal/reedengine/strand.go:815`). It then waits for each of those processes and force-kills any still alive (`internal/reedengine/lifecycle.go:1091-1128`), which includes the move itself. The move dies before it launches the new orch, leaving no orch.
     - The same window opens for any `BeamUpWorktree` caller that keeps running after the bring-up returns, such as the batten parent-dobby start (`internal/battencli/cli.go:789`).
   - **Fix:** the move must not start its relaunch while its starter is alive, for example by waiting without the cap or by reading the starter gone. Alternatively, the move must be started outside the pane's process tree.

2. **MEDIUM · scope**
   - **Location:** `internal/orchcli/cli.go:299` (`c.callerInPane = proc.IsAncestor`).
   - **Summary:** G2's "from where" is not built on Windows. `proc.IsAncestor` is always false there (`internal/proc/proc_windows.go:128-131`), so a bring-up in the orch's own pane still renews inline.
   - **Why it matters:** reed runs panes on Windows and reaps a removed pane's descendants there too (`internal/reedengine/proctree_windows.go:21-36`, `internal/reedengine/strand.go:815`). The original fault therefore remains on Windows.
   - **Disclosure:** neither the change description nor the docs say the fix is Linux-only.

Tool calls:
- One Bash call read `internal/battencli/cli.go:775-815` and `internal/loomcli/pawlwiring.go:125-150`. My context lacked the `BeamUpWorktree` callers, which I needed to check whether other in-pane callers outlive the bring-up.

I created no throwaway repositories.
