---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/moveaccount.go#moveAccountCmd
    summary: "The detached move can still remove the orch strand while the in-pane bring-up that started it runs, so it force-kills itself and leaves no orch, for `lym beam start --all` or any `BeamUpWorktree` caller that outlives the worktree's start.lock"
    fix: "In `moveAccountCmd`'s RunE (internal/orchcli/moveaccount.go), after `awaitExit(afterPID, c.sleep)`, read `proc.IsAlive(afterPID)` again. When afterPID is still alive, relaunch nothing: write an error to the watch log through `output.Err` that says the orch was not moved because the process that started the move still runs and that names the way forward (`run lym beam start again once it has ended, from outside the orch's pane`), then return. This leaves the orch running on its old account instead of removing its strand from inside the pane's process tree. reedengine's `killStrandPanes` snapshots the pane's descendant closure, and `reapPIDsBy` force-kills each pid in it, including the move while it is still a child of the bring-up. Optionally raise `moveAccountWaitCap` so that a typical `--all` run finishes inside the wait. Also correct the claim in `_lym/landing/summary.md` (`Since the child starts in its own session and outlives its parent, the old pane's removal does not end it`) to say the move relaunches only once its starter has exited. Unverified: how long a typical `--all` bring-up takes on this machine."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/proc/proc_windows.go#IsAncestor
    summary: "On Windows `proc.IsAncestor` is always false, so a bring-up in the orch's own pane still renews inline and the reported fault remains there, though reed runs panes and reaps their descendants on Windows"
    fix: "Implement `IsAncestor` in internal/proc/proc_windows.go. Walk the parent pids from `os.Getppid()` through a `windows.CreateToolhelp32Snapshot(windows.TH32CS_SNAPPROCESS, 0)` snapshot read with `windows.Process32First`/`Process32Next`, matching `ProcessEntry32.ParentProcessID`. Stop at pid 0, at a pid not in the snapshot, or at a repeat. Keep the Linux contract: pid 0 and the process itself are never ancestors. Update the `IsAncestor` line in internal/proc/doc.go to match. golang.org/x/sys/windows is already imported in proc_windows.go. Unverified: that these snapshot functions exist in x/sys v0.45.0 under those names."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchcli/accountrenew_test.go#TestStart_LiveOrchAccountCheck
    summary: The fixed behaviour, that a bring-up in the orch's own pane with a failing account check ends with a live orch strand and a watcher, has no test that would fail if it broke again; the unit rows replace the detached start with a counter, and startAccountMove does nothing under go test
    fix: "Add one tmux-tier test in internal/orchcli. Run `lym orch move-account --on-failed-check --after-pid <pid>` from a process launched inside the orch strand's pane, with the run's account failing the check. Assert a live orch strand under a new guid and a live watcher afterwards. Run it through `lym gate test` with --tier naming the tmux tier, the package ./internal/orchcli and a filter selecting that one test. Unverified: which existing tmux-tier harness in internal/orchcli (smoke_cycle_test.go, smoke_live_test.go) can host a process inside the orch's pane."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:251
    summary: "The operator reference's `The orch's account` section still says a bring-up's failed check relaunches the orch, with no word that `lym beam start` run from the orch's own pane hands the check and relaunch to a detached process whose outcome lands in the orch's watch log"
    fix: "After the line `A failed check relaunches the orch with a resume on the account the setting resolves to now, carrying the transcript there.` in docs/reference/claude-accounts.md, add: `Run from the orch's own pane, the bring-up hands that check and relaunch to a detached process that runs once the bring-up exits, and warns that it did; the outcome is in the orch's watch log.`"
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/moveaccount.go#StartAccountMove
    summary: The exported StartAccountMove doc comment lost two facts its outside caller relies on, that the child's output goes to the orch's watch log and that the call is a no-op under go test; both now sit only on the unexported startAccountMove
    fix: "In internal/orchcli/moveaccount.go, add back to the `StartAccountMove` doc comment the lines `The child's output is appended to the orch's watch log.` and `It is a no-op under go test, since the running binary there is the test binary.`"
---

### [BLOCKING] The detached move can kill itself before it relaunches the orch

**Location:** internal/orchcli/moveaccount.go#moveAccountCmd

**Issue:** `awaitExit` gives up after `moveAccountWaitCap` (30s), and the move then waits only on the worktree's `start.lock`, which `beamUp` releases when it returns (internal/orchcli/start.go:525-529).
`lym beam start --all` brings the prime up first (internal/beamcli/start.go:23-24, 51) and then keeps the same process running through every owned beam.
`BeamUpWorktree` callers (internal/battencli/cli.go:789, internal/loomcli/pawlwiring.go:139) also keep running after the bring-up.
`startDetached` uses setsid, which leaves the parent pid unchanged (internal/orchcli/spawn.go:46-57), so the move is still in the pane's process tree.
Its own `RemoveStrand` snapshots `descendantClosurePIDs` of the pane (internal/reedengine/strand.go:815), and `reapPIDsBy` force-kills each pid in it (internal/reedengine/lifecycle.go:1109-1124).
The move kills itself and the bring-up before `relaunchStrand` launches the new session, which is the reported fault again.
The change description's claim that the move's own session keeps it alive across the pane's removal does not hold, since the reap kills by pid.
Two lenses raised this, code-correctness and code-scope; it is kept once.

### [MEDIUM] The fix does not reach Windows

**Location:** internal/proc/proc_windows.go#IsAncestor

**Issue:** `wireCLI` sets `callerInPane` to `proc.IsAncestor` (internal/orchcli/cli.go:299), which is always false on Windows (internal/proc/proc_windows.go:128-131).
Reed runs panes there and reaps their descendant closure (internal/reedengine/proctree_windows.go:21-36), so an in-pane bring-up on Windows still removes its own strand inline.
The Goal asks for an orch at the end "whoever called it and from where", and neither the help text nor the change description says the fix is Linux-only.
Two lenses raised this, code-correctness and code-scope; it is kept once.

### [MEDIUM] No test pins that an in-pane bring-up ends with an orch running

**Location:** internal/orchcli/accountrenew_test.go#TestStart_LiveOrchAccountCheck

**Issue:** The new rows check only the hand-off: no inline renewal and one detached start.
`startAccountCheck` is a counter in the test (accountrenew_test.go:122) and `startAccountMove` returns at once under `go test` (moveaccount.go:55-57).
`TestMoveAccountVerb_RelaunchesOnlyOnceTheStartingProcessHasExited` runs without `--on-failed-check` and with no starter inside the pane.
The fault this change fixes broke before and leaves the hub with no orch, yet no test would catch it coming back; F1 is an instance of it.

### [LOW] The operator reference omits the in-pane hand-off

**Location:** docs/reference/claude-accounts.md:251

**Issue:** The `The orch's account` section describes the bring-up's check as an inline relaunch, while the `beam start` help and `orchcli` doc now describe the detached hand-off from the orch's pane.

### [NIT] StartAccountMove's doc comment lost facts its caller needs

**Location:** internal/orchcli/moveaccount.go#StartAccountMove

**Issue:** The watch-log and `go test` no-op lines moved to the unexported `startAccountMove`, so claudecli's reader of the exported symbol no longer sees them.

## Rejected

- Unrequested scope: every hunk traces to the Goal's demand for a running orch after a relaunch, or is forced by such a hunk (code-scope lens).
- Loosened check in `TestStart_LiveOrchAccountCheck`: the `want = nil` branch applies only to the new in-pane rows, and every existing row asserts as before.
- Missing `Root-Cause:` trailer: commit 9a050800b carries one naming the in-pane strand removal, which is the defect the diff changes.
- Merge danger `two-way`: the new flag goes to a hidden verb on the same binary that `selfexec.LymBinary` resolves, and no record format, config meaning or outward push changes.
- A relaunch that fails after the old strand is removed leaves no orch: this predates the diff on the shared `relaunchStrand` path, and the diff does not change it.
