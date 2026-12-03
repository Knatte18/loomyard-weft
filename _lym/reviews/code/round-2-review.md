---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/reedengine/listreconcile_test.go#TestListReconcilePanesLocked_MovesShellWindowStrands
    summary: "One tier-0 row still answers the fake tmux by hand for a case real tmux can be driven into. FailedFirstListingIsReturned scripts a hand-written list-panes listing and a hand-written \"no server running\" failure. At the review base that case was a tier-2 row of listreconcile_integration_test.go that killed the session on a real server. PATTERN-test-stand-ins says a stand-in's answers, failures included, are recorded and never written by hand, and that no change adds a stand-in it forbids. The file header and faketmux_test.go's header both say the fake serves only cases real tmux cannot be driven into, and this one can. The other rule families of F1 are now pure functions over reedengine's own types (clientsAtAnotherSize, parseFollowPanes/followTargetWindow, planSessionNameChecks, planShellWindowMoves, relevantWindow, ServerPanes over []serverPane), which meets the rule."
    fix: "In internal/reedengine/listreconcile_test.go, delete the FailedFirstListingIsReturned row, the listErr field and its comment, and pass nil again as the list-panes answer's error. In the same file's header, drop \"listing\" from \"an injected listing, break-out or option failure\". In internal/reedengine/listreconcile_integration_test.go, end TestListReconcilePanesLocked_BreaksAStrandOutOfTheShellWindowOnRealTmux with one more step. Take the list-panes count from calls, run mustTmuxOutput(t, e, \"kill-session\", \"-t\", exactSessionTarget(e.SessionName())), then call e.listReconcilePanesLocked(st). Require a non-nil error, and require that the call made one more listing call, counted the way the removed row's wantPaneLists counts it. Unverified: which verb name the recording fake gives that first listing (list-panes or sessionListVerb); read how wantPaneLists is counted in listreconcile_test.go before you write the count. Unverified: that the new step fails once listReconcilePanesLocked stops returning the first listing's error."
  - id: F2
    carries: F5
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:52
    summary: "The added decision fixes the before side on 8808bc6de. Measurements says the before runs ran on 062712a75 but gives no reason for the departure. The parent ruled this in scope as fixer work. Between the two commits only internal/reedengine/attach_test.go, bindings_integration_test.go and windowsize_test.go change, and those are the pin-count and click-recorder corrections of 17021a0ea and 062712a75."
    fix: "In _lym/landing/summary.md, under Measurements, after the sentence naming the commits, add one sentence. It says the before side departs from 8808bc6de and ran on 062712a75 because 17021a0ea and 062712a75 change only the pin counts and click recorders of three reedengine test files (attach_test.go, bindings_integration_test.go, windowsize_test.go), so 062712a75 is the button with tests that match it. Unverified: that the reedengine tests failed at 8808bc6de; if the writer took 062712a75 for another reason, state that reason instead."
prior:
  - id: F1
    status: open
    answer: "Every family but the listreconcile one now decides in a pure function over reedengine's own types, tested by tier-0 rows, with real-tmux steps kept for the parse and the effect. TestListReconcilePanesLocked_MovesShellWindowStrands still carries the new FailedFirstListingIsReturned row, which answers the fake by hand for a failure the review base drove on a real server."
  - id: F2
    status: resolved
    answer: "smoke_warmpath_test.go checks unreadable, reed.json and lym reed down again. smoke_coldstart_test.go has no diff against the review base. The comment that pointed at the wrong test is gone. The summary lists the dropped backward switch step."
  - id: F3
    status: resolved
    answer: "TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn steps a beam from off to on and then full, checks each step through hubgeom.Autonomy and checks that the prime stays off. It also checks the local-override error, so a wrong worktree, key, value or layer fails it."
  - id: F4
    status: resolved
    answer: "TestComposeSwitchCommand has literal posix and pwsh rows for both lines, and the click line enters #{@lym_orch_dir}. Each line also has an unresolvable-executable row."
  - id: F5
    status: open
    answer: "Ruled in scope. The summary still names 062712a75 without a reason, so this round carries it as F2 under class consistency."
  - id: F6
    status: resolved
    answer: "Measurements gives a check run for each package on fbdffc4c7 and says no rerun was taken. The later commits to reedengine add only assertions to existing tier-2 steps and start no new server."
  - id: F7
    status: resolved
    answer: "The click line is OrElse(DiscardOutput(cd), ExitSuccess), pinned literally in both dialects, and the success message names the worktree."
  - id: F8
    status: resolved
    answer: "stepAutonomy reads the level back through hubgeom.AutonomyWithRefusal. A read-back failure is its own error, and an override names the unset command. The integration test pins the override error."
  - id: F9
    status: resolved
    answer: "A lock.TrackedLockPath lock in the anchor's never-tracked lock directory spans the read, the write and the read-back."
  - id: F10
    status: resolved
    answer: "autonomy-bar reads through hubgeom.AutonomyQuietly, which logs a failed read at Debug and prints nothing."
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
    answer: "All four recordings hold the autonomy toggle in status-format[2] and the unset of both autonomy options, dated 2026-12-03."
  - id: F14
    status: resolved
    answer: "Measurements names both rows to remove, each with its highest run against the 60 s default that internal/gateslot/template.yaml sets."
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

### [BLOCKING] A tier-0 row still hand-writes a tmux listing failure that real tmux can be driven into

**Location:** `internal/reedengine/listreconcile_test.go#TestListReconcilePanesLocked_MovesShellWindowStrands`

**Issue:** Commit `b67797ad6` moved `FailedFirstListingIsReturned` out of `listreconcile_integration_test.go`.
At the review base that row killed the session on a real server and required the error.
It is now a row over the scripted fake, answering `list-panes` with a hand-written listing (`pre: %1, %2`) and the hand-written error `no server running`.
`PATTERN-test-stand-ins` requires a stand-in's answers to be recorded, failures included, and forbids any change from adding a hand-written one.
`faketmux_test.go` and `listreconcile_test.go` both say in their headers that the fake serves only cases real tmux cannot be driven into.
The review base shows this case can be driven into.
The rewritten tier-2 test, `TestListReconcilePanesLocked_BreaksAStrandOutOfTheShellWindowOnRealTmux`, no longer reaches the failed first listing.
For the other families F1 named, I read the tier-0 tests the diff adds or changes:
`TestClientsAtAnotherSize`, `TestFollowTargetWindow`, `TestPlanSessionNameChecks`, `TestPlanShellWindowMoves`, `TestRelevantWindow` and `TestServerPanes_SessionStrandsJudgesStrandsInTheirWindowAndIncarnation`.
Each calls a pure function over reedengine's own parsed types, which the rule allows.
`windowtarget_test.go` and `generation_test.go` have no tier-0 rows left in the diff.
The removed real-tmux rows of `windowtarget_integration_test.go` are still covered by the remaining real rows.
The current-window fallback is covered by `RecordedPaneOfAnotherSessionCountsAsAbsent`, and the own-window strand that reads the marker by `NoSelvageRecordedResolvesTheFirstMarkedWindow`.

### [MEDIUM] The description gives no reason for taking the before side on 062712a75

**Location:** `_lym/landing/summary.md:52`

**Issue:** The decision `Reed timing runs at tier 2` puts the before runs on `8808bc6de`.
The description says they ran on `062712a75` and does not say why.
`git diff --stat 8808bc6de 062712a75` changes only `attach_test.go`, `bindings_integration_test.go` and `windowsize_test.go` in `internal/reedengine`, which is the pin-count fix.
The parent ruled the finding in scope as fixer work, so it is carried with class `consistency`.

## Not raised: below the incremental bar

This round raises new findings only at `BLOCKING`, so these were seen and not filed:

- `internal/reedengine/ownwindow_test.go`: `TestRelevantWindow` was inserted between `TestNewAgentWindowSelected`'s doc comment and its function.
  The new test therefore carries a doc about whether a new agent window takes the viewer and about not running in parallel, though it calls `t.Parallel`.
  `TestNewAgentWindowSelected` lost its doc comment.
- `_lym/landing/summary.md`: the After column was measured on `a51f2f2b7`, before `04997584e` reworked the reedengine tier-2 tests.
  Only the one check run on `fbdffc4c7`, 49.2 s, measures a tree close to the one that lands, and it sits above every before run.
  The description puts that down to load and three serial flows but does not measure it again.
