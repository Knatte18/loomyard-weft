---
verdict: BLOCKING
findings:
  - id: F11
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:129
    summary: D9's two release steps get a 400 ms ReexecLockWait over a 100 ms hold, so a release delayed 300 ms under parallel tier0 load fails the step, and the D9 criterion's 500 ms cap on any set lock wait bars the long wait that would remove the race at no cost, since the lock wait returns as soon as the lock frees
    fix: "In D9 (decision-record.md:128-134), split the timing by step kind. The two release steps (a re-exec takes a released lock; a record with this pid and no ticks gains the ticks) set a generous `ReexecLockWait`, such as one minute, under the harness's one-minute context. The wait costs nothing there, because `lock.AcquireWriteLockWithin` polls every 10 ms and returns once the lock frees (`internal/lock/oslock/oslock.go:20`, `:57-69`). The release still follows a hold of about 100 ms, and the fresh-start wait stays below that hold. Only the rewrite step waits its `ReexecLockWait` out: keep its wait at most 500 ms with the rewrite at about 100 ms, and state that a rewrite landing after the wait posts the notice and fails the step, so that step's slack is its wait minus its hold. Beside the stall sentence at :133-134, state this failure side for the rewrite step. In the D9 acceptance criterion (decision-record.md:197), replace 'no test in `internal/dobbyengine` sets a lock wait above 500 ms' with: no test in `internal/dobbyengine` sets a lock wait above 500 ms that its step waits out, and a step that expects the lock to be taken sets a wait of a minute or less. In D9's Rationale (decision-record.md:138-140), replace 'Those waits and holds are the package's `tier0` sleep time' with: the holds and the rewrite sleep are `time.Sleep` calls and count as the package's `tier0` sleep time; a lock wait polls in a `select` on a timer, which `pattern/PATTERN-test-speed.md:364-368` leaves uncounted. Replace 'only the fresh-start subtest waits a production duration' with: only the fresh-start subtests (`loop_test.go:192`, `:481`) wait a production duration. Unverified: how long the gate's tier0 runs stall a goroutine; no stall was measured, and the 300 ms slack comes from the record's own figures."
prior:
  - id: F1
    status: resolved
    answer: D9 keeps the three rules as loop-flow steps (decision-record.md:122-126) and the criterion names them (:195). The timing of those steps is raised as F11.
  - id: F2
    status: resolved
    answer: D9 states the zero rule and that the production builder leaves the field unset (decision-record.md:119-120), and the criterion repeats it (:196). dobbydeps.go:445 is the only production Deps literal and sets neither wait.
  - id: F3
    status: resolved
    answer: D10's third bullet counts in-loop calls once per row and names the catchupflow empty-object table as the evidence (decision-record.md:148-152); the D5 criterion names the per-row count (:192).
  - id: F4
    status: resolved
    answer: D1 names the five rules (decision-record.md:41-42), and D3 adds one tier0 wiring test with one case per moved rule (:63-65). preDriveCheck (arm.go:860) and reopenWindow (window.go:66) are reached by no tier1 flow, as D3 states.
  - id: F5
    status: resolved
    answer: The sleep-seconds comparison is gone, and the criterion checks the tree with the sleep figure noted as sampled (decision-record.md:197-199). The wait cap that fix added is raised as F11.
  - id: F6
    status: resolved
    answer: The Auto-mode assumption, Open risks, the support log's Rejected alternatives and Q5 all name test-growth-guard (decision-record.md:173, :184; support-log.md:61, :78).
  - id: F7
    status: resolved
    answer: D9 says the waits are real and short (decision-record.md:121), and the Rationale names the test-chosen waits and fixed holds (:138-139).
  - id: F8
    status: resolved
    answer: D10 names the session's own whole-package tier1 command and the matching calls entry, and states that neither record holds a filter or a command (decision-record.md:155-158).
  - id: F9
    status: resolved
    answer: The D2 criterion allows testmain_integration_test.go and its TestMain seam types such as pairPushCounter (decision-record.md:189).
  - id: F10
    status: resolved
    answer: D1 states the board entry's method as the ground for table tests of unexported functions (decision-record.md:32-34).
---

### [BLOCKING] D9's release steps race a short lock wait, and the criterion bars the long wait that would remove the race

**Location:** `_lym/discussion/decision-record.md:129`, with the D9 criterion at `:197` and the Rationale at `:138-140`.

**Issue:** D9 holds the lock about 100 ms under a `ReexecLockWait` of 400 ms in every kept step.
The record names only the false-pass side, a `Run` that stalls past the hold (`:133-134`).
It misses the failure side.
If the release goroutine's 100 ms sleep runs more than 300 ms late, `AcquireWriteWithin` hits its deadline (`oslock.go:57-64`).
`Run` then returns `ErrDobbyRunning`, and a release step that expects the lock taken fails.
Today the same subtests leave up to 2.4 s of slack (`loop_test.go:465`, `:520`, `:722`).
For the release steps the slack costs nothing.
The wait polls every 10 ms and returns once the lock frees (`oslock.go:20`, `:62`), so a one-minute wait costs no more than the hold.
The criterion's cap on any set lock wait (`decision-record.md:197`) forbids that wait.
The rewrite step is different: it waits its `ReexecLockWait` out, so its slack is a cost and stays bounded.
The Rationale also says the waits are the package's `tier0` sleep time.
`PATTERN-test-speed.md:364-368` counts only `time.Sleep`, not a timer wait in a `select`, which is how the lock wait polls.
The Rationale also names one fresh-start subtest where two wait `lock.ProbeGrace` (`loop_test.go:192`, `:481`).
Those two points sit on the same hunk and go into the same fix.

## Focus verdicts

- D9's deleted lock subtests:
  each rule of `:439-460`, `:462-479` and `:517-532` has a kept step.
  The rule of `:481-499`, that a fresh start waits only the fresh-start wait, sits in D1's row of "the loop's choice of lock wait" (`decision-record.md:39`), with `TestReadsAsReexec`'s `OwnPidOtherTicks` row and the fresh refusal step.
  The refusal steps hold through `holdLoopLock` and race nothing.
  The release steps race as F11 states.
  The rewrite step's slack is bounded and stated in F11's fix.
- D9's fresh-start wait field:
  a zero value waits `lock.ProbeGrace` (`lock.go:16`).
  `dobbydeps.go:445` is the only production `Deps` literal, its sole caller is `beamcli/cli.go:678`, and it sets no wait field.
  So production still waits `lock.ProbeGrace` on a fresh start.
  Not a defect.
- D5, D9 and D10 figures:
  the hub-copy count counts each in-loop call per row, and no test file reaches `hubforge.Copy*` past the three helpers.
  It holds steady on an unchanged tree, and the catchupflow table at `catchupflow_integration_test.go:447` is the evidence that it reaches the path D5 changes.
  The `tier1` after row comes with the session's own whole-package command and its `calls` entry.
  The `tier0` sleep figure is optional and noted as sampled, so it sets no bar.
  Not a defect, apart from the sleep-accounting sentence F11 corrects.
- D1, D2 and D3 for battencli:
  the five named wired tests each have a home as a D1 row plus a case of D3's `tier0` wiring test over the `tier0` rig, which D2 and the D2 criterion allow.
  D5's git-call cut touches only `tier1` flows, so it does not conflict.
  `testmain_integration_test.go`'s `pairPushCounter` is allowed by name.
  Not a defect.

## Rejected

- interactions 1 (about 20 other wired `tier0` tests over `newFakeReceiver` have no home): D1's rule takes every rule a test proves only through seams into a pure function, and its list is "Starting candidates, which the plan confirms against the code" (`decision-record.md:29`, `:37`), so each such rule becomes a D1 move with a D3 wiring case. Asking the record to list them is the call-site enumeration the rubric's `Do not flag` list excludes.
- interactions 2 (MEDIUM, D1's mapping clause has no real-module flow in dobbyengine or battenshed): an incremental round raises new findings only at BLOCKING, and the evidence is left unverified by its own report (the error types at `create.go:149-158`).
- walkthrough F1 (no step keeps the rule that a fresh start waits only the fresh-start wait): D1 moves "the loop's choice of lock wait" into a pure function with table rows (`decision-record.md:39`), which holds that rule, and the fresh refusal step proves the wiring.
- bound-breaker F2 (LOW, the sleep-accounting sentence and the one-versus-two fresh-start subtests): not raised on its own, since an incremental round raises new findings only at BLOCKING. Both corrections sit on the D9 Rationale hunk and are folded into F11's fix.
- existing-paths reported no finding.
