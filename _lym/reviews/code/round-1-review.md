---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/hubview/runaction.go:105
    summary: "verbRefusal reads the child's stdout before cmd.Wait runs, so every verb refusal is lost and replaced by a generic text"
    fix: "In the waiting goroutine of Server.runAction, call waitErr := cmd.Wait() first and only then verbRefusal(stdout.Bytes(), waitErr). In the decision case of TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal (internal/viewcli/actions_linux_integration_test.go), also fail when got[0].Refusal holds 'gave no refusal'."
    origin: lens:code-correctness
  - id: F2
    severity: BLOCKING
    class: consistency
    location: cmd/lym/daemonwakeups_test.go:26
    summary: "Two unbounded waits the diff adds are outside the PATTERN-daemon-wakeups guard list, and the anchor move's view-action wait is outside the pattern's list too"
    fix: "Add internal/viewcli/open.go and internal/fabriccli/anchor.go to unboundedWaitFiles in cmd/lym/daemonwakeups_test.go, and add the view-action wait of moveAnchor to the What counts list of pattern/PATTERN-daemon-wakeups.md: it checks every two seconds for as long as an owner it ends holds a live view-action record, and spawns nothing. Neither file holds a time.Millisecond literal or an MS constant today."
    origin: lens:code-affected-set
  - id: F3
    severity: BLOCKING
    class: consistency
    location: internal/viewcli/runs.go:181
    summary: "viewcli repeats hubview's circling action names as literals, against PATTERN-code-conventions' one named constant"
    fix: "Export actionCirclingContinue and actionCirclingAccept of internal/hubview/actions.go as ActionCirclingContinue and ActionCirclingAccept, update their uses in actions.go, inbox.go and inbox_test.go, and use the exported constants in circlingActions at internal/viewcli/runs.go:181 and :194."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/hubview/dev.go:47
    summary: "A symlink in the dev directory makes the dev server serve any file the operator can read, to a script that can carry it off"
    fix: "Read the dev directory through os.OpenRoot(dir) and its FS(), which refuses a link that leaves the root (go.mod declares go 1.26), in devFiles.parse, devFiles.layouts, devFiles.version (dev.go) and serveStatic (server.go), in place of os.DirFS and os.ReadFile. Add to the DevMode subtest of TestServer a static/ link to a file outside the directory that answers 404; that the assertion fails on the current code is unverified."
    origin: handler
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/fabriccli/anchor.go:465
    summary: "A dobby pass that starts during the view-action wait is ended mid-way, since the passes are not read again"
    fix: "In moveAnchor merge the two wait loops into one that reads passesInFlight and deps.ViewActions each iteration, notes each non-empty reading, and leaves only when both are empty in the same iteration. Update the expected log of TestChangeAnchor to the merged order."
    origin: lens:code-correctness
  - id: F6
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-cli-cobra.md:83
    summary: "The viewcli line of PATTERN-cli-cobra does not name the packages the diff makes viewcli call"
    fix: "Add gatecli, gateslot, dobbyengine, orchcli, reedengine, shuttleengine and loomrecipe to the viewcli line's list of called packages."
    origin: lens:code-affected-set
  - id: F7
    severity: MEDIUM
    class: consistency
    location: cmd/lym/tierpurity_test.go:64
    summary: "The diff adds an exemption to an existing test's tmuxkit allowlist with no Loosened-Check trailer and no measured cause"
    fix: "Remove the tmuxkit.KillPushersOnCleanup call from internal/viewcli/farm_linux_integration_test.go and this allowlist entry if a run of that test on the branch leaves no pusher process behind, since its children already run with FABRIC_SKIP_PUSH=1 and BOARD_SKIP_GIT=1. Otherwise keep both and add, on a new commit, a Loosened-Check: trailer naming the allowlist and the measured cause, such as the pusher processes counted after the test without the call. Whether a pusher outlives the test is unverified."
    origin: handler
  - id: F8
    severity: MEDIUM
    class: design
    location: internal/battencli/cancelcmd.go:295
    summary: "On Windows the view's cancel action finds its own view-action record among the live processes and always refuses"
    fix: "In hubCancelDeps make LiveRecords drop the record whose PID is os.Getpid() from what runproc.List returns. windowsLive (cancel.go:959) then no longer lists the cancel process itself, which the view registers under the run's slug. The Windows path was read, not run."
    origin: handler
  - id: F9
    severity: LOW
    class: design
    location: internal/hubview/inbox.go#inboxPanel.Render
    summary: "A refusal kept for one halt shows under a later halt of the same run, since the outcome key is kind, slug and ask"
    fix: "In inboxPanel.Render show a done flight's refusal only when run.finished is not before item.Since; a running flight shows as now."
    origin: lens:code-correctness
  - id: F10
    severity: LOW
    class: design
    location: internal/hubview/farm.go#readFarmState
    summary: "The farm panel never shows a listener's bind cause, since it reads the state record only while the listener is live"
    fix: "Call farmlisten.ReadState whether or not farmlisten.Held answers true, and pass the record to DownReason(live), which already answers BindCause first."
    origin: lens:code-correctness
  - id: F11
    severity: LOW
    class: design
    location: internal/hubview/runaction.go#Server.serveEnd
    summary: "An end posted before the child's record is registered signals nothing and answers that the end is done"
    fix: "In serveEnd, when runproc.EndRecord returns no error and an empty list, answer 422 saying nothing was ended and to take the end again after the next refresh, instead of the done status."
    origin: lens:code-correctness
  - id: F12
    severity: LOW
    class: design
    location: internal/viewcli/farm.go#readFarm
    summary: "One task's invalid beam.gate_host fails the whole farm read, which removes the farm and throttle switches"
    fix: "Give hubview.FarmFacts an overrides cause, set it in readFarm from a failed readGateHostOverrides instead of returning the error, and show it in templates/farm.html where the overrides list stands."
    origin: lens:code-correctness
  - id: F13
    severity: LOW
    class: design
    location: internal/hubgeom/autonomyset.go:55
    summary: "The autonomy child stays in the server's process group, so Ctrl-C on a hand-run lym view serve cuts the write the stop waits for"
    fix: "Call proc.Detach(command) before command.Start in hubgeom.SetAutonomy, as runaction.go does for its children. That no import rule of hubgeom refuses internal/proc is unverified."
    origin: handler
  - id: F14
    severity: LOW
    class: scope
    location: internal/hubview/templates/header.html
    summary: "D10 says the header follows the spec, which asks for one square per gate slot and an amber, red and blocked state on account bars"
    fix: "Render one square per slot of the hub's pool, filled when held, and give each account bar a class for past 80 percent, for 100 percent and for a blocked account with blocked_until in its title, carrying BlockedUntil from the account overview into hubview.AccountWindow (docs/design/gui/spec.md, Header H2 and H4). Where the slot total is read from is unverified."
    origin: lens:code-scope
  - id: F15
    severity: NIT
    class: design
    location: internal/viewcli/open.go#awaitActionsAndEnd
    summary: "When the cap fires with no action listed, the refusal reads that the server waits for these actions and names none"
    fix: "When actions is empty at the cap, answer that the hub view server has not ended yet and to run lym view open again."
    origin: lens:code-correctness
  - id: F16
    severity: NIT
    class: scope
    location: internal/hubview/pages.go#writePage
    summary: "A dev server's refusal page carries neither the dev mode mark nor the reload script, against D15"
    fix: "Carry the dev mark and the reload interval into refusalPage and render them in templates/refusal.html as header.html and frame.html do."
    origin: lens:code-scope
---

### [BLOCKING] Every verb refusal is lost

**Location:** `internal/hubview/runaction.go:105`

**Issue:** The line is `refusal := verbRefusal(stdout.Bytes(), cmd.Wait())`.
Go evaluates the two calls left to right, so `stdout.Bytes()` is taken right after `Start`, before the child wrote anything, and while the copy goroutine writes the buffer.
A refusing verb shows "the verb ended with exit status 1 and gave no refusal; the server log holds its output", and the log does not hold it.
D9 asks for the verb's refusal under the item.
The tier1 tests only ask for a non-empty refusal, which the generic text satisfies.

### [BLOCKING] New unbounded waits are outside the wakeup guard

**Location:** `cmd/lym/daemonwakeups_test.go:26`

**Issue:** `PATTERN-daemon-wakeups` is enforced by a sub-second scan over a declared file list.
`awaitActionsAndEnd` in `internal/viewcli/open.go` was added to the pattern's list but not to the test's.
The view-action loop in `internal/fabriccli/anchor.go` has no deadline, a hung child holds it, and it is in neither list.

### [BLOCKING] Circling action names repeated as literals

**Location:** `internal/viewcli/runs.go:181`

**Issue:** `circlingActions` writes `"circling-continue"` and `"circling-accept"`, which `internal/hubview/actions.go` declares as constants.
A rename there silently drops both buttons.
`PATTERN-code-conventions` requires one named constant for a name that can go stale.

### [MEDIUM] Dev directory symlinks escape the directory

**Location:** `internal/hubview/dev.go:47`, `internal/hubview/dev.go:81`, `internal/hubview/server.go:278`

**Issue:** `os.DirFS` follows links out of its root.
D15 accepts that a writer of the dev directory, a tented agent included, serves script on the server's origin and reads the panels.
With a link under `static/` or `templates/`, that writer also gets any file the unsandboxed server can read, such as one its tent hides, and the script can navigate it away.

### [MEDIUM] A dobby pass can be cut during the view-action wait

**Location:** `internal/fabriccli/anchor.go:465`

**Issue:** The move waits out the passes, then waits for view actions for as long as a child lives, and never reads the passes again.
A pass that starts in that time is ended by `EndDobbies`.

### [MEDIUM] PATTERN-cli-cobra's viewcli line is stale

**Location:** `pattern/PATTERN-cli-cobra.md:83`

**Issue:** The line lists what `viewcli` calls, and the diff adds calls into packages it does not name.

### [MEDIUM] A test allowlist widened without a trailer

**Location:** `cmd/lym/tierpurity_test.go:64`

**Issue:** Commit `9b45d0e54` adds an exemption to a check that exists at the review base.
No commit of the range carries a `Loosened-Check:` trailer, and the message gives no measured cause.

### [MEDIUM] The cancel action refuses itself on Windows

**Location:** `internal/battencli/cancelcmd.go:295`

**Issue:** The view registers the `batten cancel` child under the run's slug.
On Windows `windowsLive` lists every live record of that slug, the cancel process included, both before it writes the intent and after the run's processes are ended.
The refusal then tells the operator to `taskkill` the cancel's own pid.

### [LOW] A stale refusal shows under a later halt

**Location:** `internal/hubview/inbox.go`, `inboxPanel.Render`

**Issue:** Outcomes are never dropped and survive a re-exec, and every halt of a run has the same key.

### [LOW] The farm panel hides the bind cause

**Location:** `internal/hubview/farm.go`, `readFarmState`

**Issue:** A listener that exited on a failed bind is not live, so its record is not read and the panel says the next `lym gate test` starts a listener.

### [LOW] An end can report done while the child runs

**Location:** `internal/hubview/runaction.go`, `Server.runAction` and `Server.serveEnd`

**Issue:** The flight is published before `runproc.Register`, and `serveEnd` ignores the empty list `EndRecord` returns when no record matches.

### [LOW] One bad task setting removes the farm switches

**Location:** `internal/viewcli/farm.go`, `readFarm`

**Issue:** A failure in the overrides list fails the whole read, so the panel shows only the cause and `checkMachine` refuses every throttle action.

### [LOW] Ctrl-C reaches the autonomy write

**Location:** `internal/hubgeom/autonomyset.go:55`

**Issue:** The `lym config` child is not detached, unlike the action children.
A terminal SIGINT to a hand-run server reaches it, although D1's hold is meant to let the write finish.

### [LOW] Header parts of the spec are missing

**Location:** `internal/hubview/templates/header.html`

**Issue:** H2 shows counts instead of one square per gate slot, and H4's bars have no threshold or blocked state.
Card 8 words both without them, but D10 says the header follows the spec.

### [NIT] Empty action list in the cap refusal

**Location:** `internal/viewcli/open.go`, `awaitActionsAndEnd`

**Issue:** A server slow to end with nothing in flight produces "still waits for these actions: ;".

### [NIT] Refusal pages lack the dev mark and reload

**Location:** `internal/hubview/pages.go`, `writePage`

**Issue:** The mark is only in the header fragment and `dev.js` only in `frame.html`, so a broken `view.yaml`'s refusal page neither says dev mode nor reloads once fixed.
