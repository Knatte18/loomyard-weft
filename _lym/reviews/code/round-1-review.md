---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/arm.go:100
    summary: The pre-launch parent wait ignores how much of the arm verb's 7s budget is left. A slow first query makes the wait run into the ctx deadline, so the arm fails outright instead of falling back to the stand-in, and the log carries only a bare context deadline error.
    fix: "In awaitParentBeforeLaunch (internal/kwinplace/arm.go), compute the wait's deadline as f.now().Add(armParentWait). When ctx has a deadline, clamp it to that deadline minus armScriptLockWait, so the follow-up Query and Arm keep room. When the clamped deadline is already past, skip the wait and fall to the stand-in with the give-up log line. Wrap each error returned from the function with the step that failed: fmt.Errorf(\"kwinplace: wait for the parent window's place before the launch: %w\", err) for the awaitParent error, and fmt.Errorf(\"kwinplace: query KWin again once the parent's place settled: %w\", err) for the re-query. Keep %w so callers can still match context errors."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/arm.go:104
    summary: When the parent wait gives up, awaitParentBeforeLaunch returns the snapshot taken before the wait. The stand-in then misses a parent window that KWin showed during the wait, and the placement after launch moves the window once it has shown.
    fix: "In awaitParentBeforeLaunch (internal/kwinplace/arm.go), on the give-up path (awaitParent error with ctx.Err() == nil), log as now, then query KWin again the same way the settled path does: f.Query(ctx, tilingOutput, f.now(), armScriptLockWait). Return that fresh snapshot with ReadPlaces(placesPath). On a failed re-query, return the wrapped error as F1 describes. Update the function's doc comment, which now says a wait that gives up returns snap, to say both paths read KWin again. Add no new test row: AParentThatNeverSettlesCountsFromAStandIn can gain an onSleep that appends planWindow(9, \"d3\") with reopen's PID 9 and title, and assert the arm goes to the step from d3 under mode next. That row change is optional, and it is unverified that the row fails once the re-query is removed."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/kwinplace/runner.go#Disarm
    summary: "The goal asks that when the arm fails, the run's log names why. An arm script that loads but never sees its window (the title-match or timing cause the goal names) still leaves no log line: disarm warns only when the unload itself fails."
    fix: "In Runner.Disarm (internal/kwinplace/runner.go), before unloadPlugin, ask KWin whether the plugin is still loaded with the same qdbus isScriptLoaded call unloadPlugin uses. When the answer is true, the script never saw its window, since it unloads itself once it has moved the window. Return that fact to Flow.disarm (internal/kwinplace/flow.go:260), for instance as an exported sentinel error the field's func(ctx, plugin) error signature can carry, joined with any unload error. In Flow.disarm, log a Warn that the script armed before the launch never saw the window, naming the worktree and req.Title, the title the script matched on. Unverified: that the arm script has always unloaded itself by the time awaitWindow first sees the window. If KWin can show the window before the script's own unload completes, the check must allow for that race, for instance by polling isScriptLoaded briefly before concluding the script missed."
---

The range is one commit, 6e4485ebd, over `internal/kwinplace/arm.go`, `arm_test.go` and `doc.go`.
It removes the early return in `Flow.ArmDesktop` for a parent whose place is not known.
In its place, the code waits briefly for the parent's entry, queries KWin again once the entry settles, and otherwise counts from `StandInAnchor`, passing the same counted and fallback flags `placeLocked` passes.
For the same snapshot and places, the pre-launch plan and the post-launch plan reach one target, except where the post-launch wait outlasts the pre-launch bounds.
The change description names that exception.
The `Root-Cause:` trailer names the removed early return.
The tests are three rows of the existing table test, each from literals, and each fails on the old code.
The doc changes match the new behaviour and do not name the tooling.
No finding is BLOCKING.

### [MEDIUM] Parent wait is not bounded by the arm verb's remaining budget

**Location:** `internal/kwinplace/arm.go:100`

**Issue:** The first `Query` can hold up to `armScriptLockWait` (5s) of the 7s `ArmVerbBudget` (`internal/kwinplace/child.go:48`, `internal/reedcli/armwindowchild.go:81`).
The parent wait then gets a deadline of now plus 3s, which is not clamped to the ctx deadline.
`awaitParent` returns `ctx.Err()` (`parentwait.go:42-43`) and `arm.go:101-102` returns it unwrapped.
The arm then fails, and the window opens on the active desktop, which is the defect this change removes.
The log line at `armwindowchild.go:86` says only `context deadline exceeded`, short of the doc comment's "the error says why" and the goal's "the run's log names why".

### [MEDIUM] A wait that gives up plans from the snapshot taken before the wait

**Location:** `internal/kwinplace/arm.go:104`

**Issue:** An entry that is present but unsettled means the parent's window was launched and may show during the 3s wait.
`StandInAnchor`'s first rule reads the parent's window from `snap` (`planner.go:60-61`), but the give-up path returns the pre-wait `snap`.
The stand-in then falls through to the first hub home or the current desktop.
The placement after launch sees the parent's window, plans another desktop and moves the window after it has shown.
The settled path of the same function queries again for this reason (`arm.go:95`), so the two paths disagree.

### [MEDIUM] A loaded arm script that misses its window is not logged

**Location:** `internal/kwinplace/runner.go#Disarm`

**Issue:** The goal names the arm script missing the window by title or timing as a cause, and asks that the log name why an arm fails.
`Flow.disarm` (`flow.go:257-268`) warns only when the unload fails.
`unloadPlugin` (`runner.go:358-376`) returns nil once the script has unloaded, whether or not it was still loaded and so had missed the window.
The change description declines this log because the operator's logs showed the script was never loaded.
That accounts for the reported cases, but the goal's log requirement covers every arm failure.

## Rejected

- The code-tests lens noted that `AParentThatNeverSettlesCountsFromAStandIn` resolves to the current desktop d1 in the harness, so on its own it does not tell the stand-in from a current-desktop anchor. Not a finding: `AParentWithNoEntryIsFoundByItsTitle` does tell them apart, and the rubric raises no finding for one missing case.
- Pre-launch and post-launch plans differ for a parent whose entry settles after the 3s pre-launch wait but within the 180s post-launch wait. Not a finding: holding a launch for minutes is no option, the post-launch placement still corrects the desktop, and the change description names this case.
- The merge-danger call of `two-way` with blast radius `kwinplace` holds: the diff changes no record format, no config meaning and pushes nothing.
