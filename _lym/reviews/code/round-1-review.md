---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/farmserve/runner_integration_linux_test.go:200
    summary: TestRunnerMode, which the board entry names first beside TestArea, gets no change, and no record or trailer accounts for leaving it.
    fix: "In internal/farmserve/runner_integration_linux_test.go, find the cause of TestRunnerMode being killed by its memory cap, the failure the entry names, and remove that cause in a new commit carrying a Root-Cause: trailer that names the defect. Start from the farmserve gate logs and the landing records of the week 2026-12-05 to 2026-12-11. Unverified: the summary says the last failure was on 2026-12-06. Commit 5c9df5080 (2026-12-05) addresses the update bind and the CPU watchdog, not a memory-cap kill, so it is no evidence the memory-cap failure is gone. If the logs show no cause the fixer can act on, update _lym/landing/summary.md to say which logs were read and what they show, so the parent can rule on the gap."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/module_test.go:411
    summary: The holder-gone step steps the sweep until any unanswered event shows, with no bound, so the chaser can settle the forward instead and a broken removed-holder sweep would still pass.
    fix: "In TestModule_RelaysAQuestionThroughTheOrch, after w.stepUntilUnanswered(thirdForward.ID, isSweepWait), assert that message thirdForward.ID was settled as holder-gone and not by the chaser. The sweep settles with creelengine.UnansweredHolderGone (sweep.go:271), the chaser with creelengine.UnansweredNoReply (chase.go:207), and settleUnansweredLocked writes the reason on the unanswered record (chase.go:270). Unverified: whether creelengine.LogEntry.Reason (log.go:18) carries that reason for an unanswered entry. If it does, read the entry from w.store.Log(creelengine.LogFilter{ID: thirdForward.ID}) and compare its Reason to creelengine.UnansweredHolderGone. If it does not, bound the stepping instead: let the helper take at most goneAfterSweeps+1 new sweep waits for this step, so the clock cannot pass the chaser's chain. Unverified: that the step fails once the sweep's holder-gone settle is broken."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/areacli/area_test.go:728
    summary: TestArea is only partly fixed. The entry's named failures, timeouts on a live tmux server or a supervisor record, stay open, and the summary itself leaves the live tmux server after area stop unexplained.
    fix: "In internal/areacli/area_test.go, find what starts a tmux server outside the area after `lym area stop` in AHubRunningOutsideItsAreaNeedsAStop, the failure _lym/landing/summary.md lists as open, and remove that cause in a new commit carrying a Root-Cause: trailer. If the logs do not show the cause, update the summary's TestArea section to name the logs read and the failures still unexplained, so the parent can rule on the gap."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli
    summary: TestSmokeProviderlessHubFlows, one of the six tests the entry asks to fix, gets no change. The summary sets it aside without a ruling.
    fix: "site not found — find TestSmokeProviderlessHubFlows in internal/loomcli. Its two failures the summary cites are a prebuilt lym binary that was gone when the test ran it, and `reed status` finding no session. Remove the cause of at least the prebuilt-binary failure in a new commit carrying a Root-Cause: trailer. If neither cause can be found from the logs, state in _lym/landing/summary.md which logs were read, so the parent can rule on the gap."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/areacli/area_test.go:92
    summary: The entry asks for bug fixes to recurring tests, and no commit of the range carries a Root-Cause trailer naming the defect it removes.
    fix: "Add a new commit to the branch (never amend) whose message carries one `Root-Cause:` trailer per fixed test, each naming the defect from the existing commit bodies: the board's detached pusher started by host-shell commits, which outlives the verb so `lym area start` refuses (internal/areacli/area_test.go); the sweep steps taken before the removed-holder sweep rearmed (internal/autonomyengine/module_test.go); and the 300 ms cap with 700 ms grace lease passing before the runner started the tier (internal/gatecli/detachfront_integration_test.go). The commits that fix F1, F3 and F4 carry their own trailers."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/area_test.go:599
    summary: The early return after StartBootsAServerInsideTheDomain also fires on soft t.Errorf checks made once the area is up, so a run with a live area skips every later step.
    fix: "In TestArea, set a flag inside StartBootsAServerInsideTheDomain right after the boot call succeeds at area_test.go:632-635, for example `booted = true`, and gate the return at area_test.go:728-731 on that flag instead of t.Run's result, so later steps still run when only a soft check of the start step failed. Keep the comment, narrowed to a start or boot that failed."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/detachfront_integration_test.go:633
    summary: The passed-lease step passes its grace as the inline literal 1m, while the file keeps every flow grace in its named grace constant block, which the diff emptied of abandonGrace.
    fix: "In the const block at detachfront_integration_test.go that opens with the comment The graces of the runs a flow starts, add `abandonGrace = \"1m\"` with a comment saying it outlasts any start of the runner on a loaded machine, since the step passes the lease by hand. Replace graceEnv(\"1m\") at line 633 with graceEnv(abandonGrace)."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:14
    summary: The change description says the area keeps only LYM_ variables and its grants. keepsInArea also keeps PATH, HOME, USER, LOGNAME, SHELL, TERM, COLORTERM, LANG, TZ and the locale variables.
    fix: "Reword _lym/landing/summary.md line 14 to say that processes inside the area never take the variable, because the area keeps only a fixed allow-list of host variables and its grants' names, and FABRIC_SKIP_PUSH is in neither."
---

### [BLOCKING] TestRunnerMode left unaddressed

**Location:** `internal/farmserve/runner_integration_linux_test.go:200`
**Issue:** The amended entry says to fix the six named tests one by one, `TestArea` and `TestRunnerMode` first. The diff leaves `TestRunnerMode` unchanged. The record has no `Added after Discussion` entry or ruling, and no commit carries a `Pattern-Departure:` trailer. The summary's reason, that the last failure was on 2026-12-06 after commit 5c9df5080, does not match the entry's cause: 5c9df5080 steadies the update bind and the CPU watchdog, while the entry names a kill by the memory cap.

### [MEDIUM] Holder-gone step can pass through the chaser

**Location:** `internal/autonomyengine/module_test.go:411`
**Issue:** `stepUntilUnanswered` steps by each new sweep wait, up to 50 s, until an `unanswered` event shows, and nothing bounds it but ten real seconds. `forwardOf` reads the third forward as the orch, so the chaser holds that message too, and `Clock.Advance` fires every timer that falls due. Both the sweep and the chaser log the same `unanswered` event, and `awaitEvent` matches only the event name. So the step labelled settled as holder-gone no longer pins which path settled it. The missed-rearm race the commit names is fixed, and the deferred stop and join now also run when `awaitEvent` fails the test.

### [MEDIUM] TestArea's named failure modes stay open

**Location:** `internal/areacli/area_test.go:728`
**Issue:** The diff removes one cause: a detached pusher from host-shell commits makes `lym area start` refuse. `FABRIC_SKIP_PUSH` reaches every host-side env slice, since `rig.env` is the embedded `h.env`, the four clones copy it, and `other` is copied after the append. It never enters the area. The entry, though, describes `TestArea`'s failures as timeouts on a live tmux server or a supervisor record, and the summary leaves the live tmux server after `area stop` open with no ruling.

### [MEDIUM] TestSmokeProviderlessHubFlows left unaddressed

**Location:** `internal/loomcli`
**Issue:** The entry counts six failing runs for this test and asks to fix it. The summary sets it aside because its two causes differ, and no ruling accepts that.

### [MEDIUM] No Root-Cause trailer on the range

**Location:** `internal/areacli/area_test.go:92`
**Issue:** The answer key is a decision record alone, and it asks to fix bugs. None of the three commits carries a `Root-Cause:` trailer. Their prose bodies name the defects, and those claims match the code each commit changes.

### [LOW] Early return in TestArea is broader than its reason

**Location:** `internal/areacli/area_test.go:599`
**Issue:** `t.Run` returns false for any failed check of the start step, including soft `t.Errorf` checks made after the area booted. The comment's reason, that each later step would only wait out its bound, holds only for a start or boot that failed. No pass or fail outcome changes, so this loosens no check. It only skips diagnostics.

### [LOW] Inline grace literal

**Location:** `internal/gatecli/detachfront_integration_test.go:633`
**Issue:** The file names every cap and grace in two const blocks. The step now passes `graceEnv("1m")` inline after the diff removed `abandonGrace`. The step itself is correct: `holdRun` returns only after the tier's invocation is recorded, so `expireLease` runs while the tier is running. `leaseCap` and `abandonGrace` have no other users.

### [LOW] Summary misstates the area's environment filter

**Location:** `_lym/landing/summary.md:14`
**Issue:** `keepsInArea` keeps `keptNames`, the locale variables and the grants' names, not only `LYM_` variables. The conclusion, that `FABRIC_SKIP_PUSH` does not enter the area, still holds.

## Rejected

- code-scope F4, `TestFarmFlowsOnOneLiveFarm` unaddressed: the test no longer exists in the tree, commit 34b2b4896 replaced it before this run, and the summary says so. The diff has nothing to change for it.
