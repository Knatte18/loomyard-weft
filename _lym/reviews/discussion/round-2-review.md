---
verdict: BLOCKING
findings:
  - id: F10
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: "_lym/discussion/decision-record.md#D4"
    summary: "D4's loomcli tier1 bullet folds each single-case flow into the family whose hub shape it shares or where D2 moved its rule, but resumerefusal, brokerrun and smoke_prebootstrap use hubs no family uses and D2 moves nothing, so three flows, the stencilpins step's destination and resumerefusal's origin-record heal case have no home"
    fix: "In D4's `internal/loomcli`, `tier1` bullet, replace the clause `each single-case tier1 flow folds into the family whose hub shape it shares, or goes where D2 moved its rule, stencilpins excepted as below` with one named home per single-case flow, written the way the `lintfamily` sentence is. Evidence: `resumerefusal_integration_test.go:41` and `brokerrun_integration_test.go:63` call `newWiredPairFixture`, which copies `providerlessHubRegistration` (`internal/loomcli/smoke_helpers_test.go:154-160`); `smoke_prebootstrap_integration_test.go:68` calls `newBadReedUpFixture` over `badReedUpRegistration` (`smoke_helpers_test.go:365-394`); no `*family*_test.go` file uses either template, since the families use `pairHubRegistration`, `beamHubRegistration` and `backendPairHubRegistration`. `prreview_mail` and `notifystamp` use `pairHubRegistration`, so their fold into a pair-hub family stands. Name these homes: (1) `TestLoomVerbsOverABadReedPair` stays as its own flow over `badReedUpRegistration`, shares no family hub, and is the flow the stencilpins step joins, so the phrase `the flow that holds the smoke_prebootstrap steps after the fold` becomes `TestLoomVerbsOverABadReedPair`. (2) `resumerefusal` and `brokerrun` either fold into one flow over `providerlessHubRegistration` or each stay as their own flow; the record picks one. (3) Add a sentence for `resumerefusal`'s second case, the bootstrap committing an origin record a crash left untracked (`resumerefusal_integration_test.go:66-99`). That case guards run state: its doc at line 35-36 says an untracked record would permanently fail `fabricengine.Clean`'s first precondition row. Today it enters through the unexported `c.wire` and `c.seedAndCommitBootstrap`, so D4 must give it an entry that meets D4's exported-surface criterion. Offer `lym loom step` in `TestLoomVerbsOverABadReedPair`: the test removes the tracked origin record, commits, writes it uncommitted with `fabricengine.WriteOrigin`, then enters through `lym loom step`. Today's subtest makes the same moves. `loomPreStepUnmarked` runs `seedAndCommitBootstrap` before `reed.Up` (`internal/loomcli/arm.go:720,731`), so the heal happens before the refusal at reed Up, and the step asserts the origin path clean. Unverified: that this flow's state at that point lets the bootstrap reach its origin commit, and that `runBrokerRun` (`brokerrun_integration_test.go:36`) enters through a surface `PATTERN-loom-core` lists; I did not read either."
  - id: F11
    severity: BLOCKING
    class: decision
    origin: lens:bound-breaker
    location: "_lym/discussion/decision-record.md#Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package"
    summary: "The parent's added entry runs the redundancy report with -tags integration,tmux, which selects tier0 alone, and calls the after-cut report the proof that no deleted test held a rule alone, which PATTERN-test-speed and D5 deny; its cards-only-for-flows-and-rows line also leaves D3, D8 and the builderCallCap work without a card"
    fix: "For the run's parent, which alone records or replaces an added entry (`lym loom decision add` or `lym loom decision replace`); the writer cannot edit it. Three questions need its answer. (1) The command: `tierSelection` ignores a tag that names no tier and falls back to tier0 (`cmd/testtiming/main.go:217-233`). So `-tags integration,tmux` sets `LYM_TEST_TIER=0`, and `redundancyTags` uses a given `-tags` in place of the default `tier0,tier1,tier2` (`cmd/testtiming/redundancy.go:19,61-69`). Every tier1 test skips, so loomcli's single-case flows and planglyph's eight tier1 tests are never listed, and the kept tier1 flows count as covering nothing. The choices: `-tags tier0,tier1`, or drop `-tags` to take the default with tier2. (2) The claim: the entry says the after-cut report `is the proof that no deleted test was the only holder of a rule`. `pattern/PATTERN-test-speed.md`'s Test economy section says a candidate in the report `is evidence, not a verdict: coverage blocks do not see assertions`, and keeps a candidate whose assertions differ from its covering tests. D5's line `docs/benchmarks/test-redundancy.md is evidence, never a verdict` says the same. The choices: restate the report as evidence the coder checks by hand against the kept row or flow, or keep the proof claim and rule on the conflict with the PATTERN background. (3) Cards: the entry gives cards only to new broad flows, core rows and one deletion card per package. The record also asks for D3's rigs, D8's text and allowlist updates, D4's `builderCallCap` lowering, and the Notes' `the rig card precedes its flow and fold cards`. The choices: say those get cards, or say which card carries each. Once the parent answers, the writer reconciles D5's evidence line and the support log's Rejected alternative `Deleting by docs/benchmarks/test-redundancy.md's removable lists` with the answer."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F1
    location: "_lym/discussion/decision-record.md#D2"
    summary: "D2's notice-stamp verdict calls the autonomy assertion a lower package's own answer, but which seam stamps is loomcli's own wiring: the driver and pre-push seams post through NotifyParentHalt and the budget notice through unstamped NotifyParent, so D5's deletion of that assertion removes loomcli's only test of the split"
    fix: "In D2's `internal/loomcli` sub-bullet `The notice stamp`, after `nothing moves`, replace `and the autonomy assertion is a lower package's own answer under D5` with: `the stamp's format is orchcli's own answer, but which seam stamps is loomcli's wiring. The driver seam (internal/loomcli/drivewiring.go:207) and the pre-push check (internal/loomcli/prepush.go:207) post through orchcli.NotifyParentHalt, and the verify-budget notice posts unstamped through orchcli.NotifyParent with loomcore.ParentNoticeLine (internal/loomcli/wiring.go:960). So the notifystamp flow's per-seam assertion of which notice carries the autonomy stays, in the pair-hub family it folds into, and only its check of the stamp's format goes.` In D5's lower-package list, change `runpusher's parent-push settle rules and orchcli's autonomy stamp in loomcli's flows` to `runpusher's parent-push settle rules and the format of orchcli's autonomy stamp in loomcli's flows`. Evidence: `internal/orchcli/notify.go:91-113`; `internal/orchcli/notifyhalt_integration_test.go:66-127` tests the stamp, not loomcli's choice of seam; `internal/loomcli/notifystamp_integration_test.go:131-199`. Unverified: that the kept per-seam assertion, once folded, still fails when a halt seam is switched to `NotifyParent`."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F2
    location: "_lym/discussion/decision-record.md#D2"
    summary: "D2's burlerengine function cannot keep today's order as stated: the fork audit it takes as a fact runs today only for a done fixer under a fan and logs warnings, the review's assist copy runs before the outcome branch, and the caller's errors.Is classification D5 leans on sits outside every row"
    fix: "In D2's `internal/burlerengine` bullet, make three changes. (1) Before `Then the outcome`, add that for a review the assist reports are copied with `keepAssistReports` once the run-error branch passes, whatever the outcome (`internal/burlerengine/review.go:291-295`). (2) Replace `Then, for a fix, the fork-audit error, which outranks a failed gate` with: `Then, for a done fixer under a fix fan, the fork audit, which the function computes from the chair's fork audit and the lens count with auditFixRound (internal/burlerengine/cluster.go:940-969, which does no I/O). A violation outranks a failed gate. The caller logs the audit's warnings and sets Forks and Warnings only when the result says the audit ran (fix.go:369-381).` (3) Change `The function's result names which read is due next` to `The function's result names the ordered reads still due`, so `keepAssistReports` then return, and `keepAssistReports` then `acceptReview`, are both expressible. In D4's `internal/burlerengine`, `tier0` bullet, add that the engine flow drives a run error through the caller's `errors.Is` classification. That classification includes the single-fixer `ErrRequirementsUnmet` case today's row pins (`internal/burlerengine/fix_test.go:315`). The mapping from error to the function's booleans then stays reached by a kept test once D5 deletes the narrow tests (`review.go:278-287`, `fix.go:357-367`). Unverified: that `fakeShuttle` can return a start error inside the engine flow; I read only the scripted `halfScript{startErr: ...}` row at `fix_test.go:315`."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F3
    location: "_lym/discussion/decision-record.md#D6"
    summary: "D6 says package_costs holds the newest cost of any run on the machine and --slug does not filter it, but runReport drops other slugs' records before it computes latest, so the claim is false and the pin cited for it says the opposite"
    fix: "In D6, replace `since package_costs holds the newest cost of any run on the machine and --slug does not filter it.` with `read with lym gate report --slug test-cut-loom-plan right after the call: --slug drops other slugs' records before latest is computed (internal/gatecli/report.go:177-178, 269-270, 328-333), so the entry is this run's newest cost of the package and tier, and the match on latest.measured, the tier run's start, and latest.host picks the call's own.` In the same paragraph's tool-facts sentence, keep `--slug keeps one slug's records` and add the `report.go` lines as its pin. In the `Review: D6` criterion, add `read with --slug test-cut-loom-plan` after `the entry`."
  - id: F15
    severity: LOW
    class: design
    origin: lens:interactions
    carries: F4
    location: "_lym/discussion/decision-record.md#Acceptance criteria"
    summary: "The D2 criteria ask each moved rule's table, and burlerengine's, to reach every branch of the function, a row per branch the test-economy rule does not admit"
    fix: "In the first `D2` criterion, delete `and the table reaches every branch of the function,`. In the `D2: burlerengine's table` criterion, delete `and reaches every branch, the catch-all run error included`. The test-economy rule (`/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/loom/loom-fragment-test-economy.md`) says a table `need not hold a row for every item`, a case gets a row of its own only when it broke before or guards something critical, and `Any other case, branch, refusal or key is caught by a broad test or goes untested`. The round-1 fix text for F4 brought the every-branch clause in."
  - id: F16
    severity: LOW
    class: design
    origin: lens:walkthrough
    carries: F5
    location: "_lym/discussion/decision-record.md#D4"
    summary: "The stencilpins step's `after a seed` names no bootstrap seed, though the pre-bootstrap flow seeds through a helper that writes no pins, and `The stencilpins file and its test go` can be read as the production stencilpins.go or the kept tier0 stencilpins_test.go"
    fix: "In D4's `internal/loomcli`, `tier1` bullet, replace `after a seed, the step edits an installed stencil, enters again through lym loom step` with `the step drops the run's status file and enters through lym loom step, whose bootstrap seeds and writes the pins before reed Up refuses (internal/loomcli/arm.go:720,731; sharedbootstrap.go:149-176); it then edits an installed stencil, enters again through lym loom step`. The flow's helper `seedAndCommitStatus` calls `loomshed.Seed` directly and writes no pins, so every later bootstrap meets `ErrSeedExists` (`smoke_helpers_test.go:280-289`). Replace `The stencilpins file and its test go.` with `internal/loomcli/stencilpins_integration_test.go goes; stencilpins.go and stencilpins_test.go, which holds editInstalledStencil and TestResumeVerb_NamesStencilsChangedSinceTheRunStarted, stay.` Unverified: that the bad-reed pair's wiring sets `runDeps.Geom.StencilsDir` to a directory with installed stencils; I did not read where the step's wiring sets it."
prior:
  - id: F1
    status: open
    answer: "Each named candidate now has a verdict and the loomcore functions cited exist, but the notice-stamp verdict misreads loomcli's per-seam wiring; carried as F12."
  - id: F2
    status: open
    answer: "The precedence is now named, but the fork audit, the assist-copy order and the caller-side classification are not kept as stated; carried as F13."
  - id: F3
    status: open
    answer: "--no-carry and the processes evidence are in, but the --slug statement is false per internal/gatecli/report.go; carried as F14."
  - id: F4
    status: open
    answer: "The per-finding and per-marker rows are gone, but the every-branch clause the fix brought in still asks a row per branch; carried as F15."
  - id: F5
    status: open
    answer: "The step is given, but its host flow is undefined (F10) and its seed precondition and file naming are open; carried as F16."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

### [BLOCKING] Three single-case loomcli flows and the origin-record heal case have no home

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** D4 folds each single-case `tier1` flow into the family whose hub shape it shares, or sends it where D2 moved its rule.
Round 1 changed D2 to move no `loomcli` rule, so the second branch is empty.
`resumerefusal` and `brokerrun` run over `providerlessHubRegistration`, and `smoke_prebootstrap` over `badReedUpRegistration`, and no family flow uses either hub.
The stencilpins step's host, "the flow that holds the `smoke_prebootstrap` steps after the fold", is therefore undefined.
`resumerefusal`'s second case guards run state and enters through the unexported `seedAndCommitBootstrap`.
D4 settles that entry problem only for `stencilpins`, so this case falls outside the exported-surface criterion or is lost.
Three lenses found this independently.

### [BLOCKING] The parent's redundancy-report entry measures tier0 alone and calls the report proof

**Location:** `_lym/discussion/decision-record.md`, the `Added after Discussion (parent, 2026-12-19)` entry

**Issue:** The prescribed `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package>` names no tier tag, so `tierSelection` selects tier0 and every tier1 test skips.
The entry also calls the after-cut report the proof that no deleted test held a rule alone.
`PATTERN-test-speed`'s background says coverage blocks do not see assertions and a candidate is evidence, not a verdict, and D5 says the same.
The entry's card rule also leaves the record's rig, text, allowlist and cap work without a stated card.
Only the parent can change the entry.
The writer's follow-up changes to D5 and the support log wait on its answer.

### [MEDIUM] The notice-stamp verdict misreads loomcli's per-seam wiring

**Location:** `_lym/discussion/decision-record.md#D2`

**Issue:** `orchcli` owns the stamp's format, and `loomcli` decides which seams stamp.
D5 deletes a lower package's answer only where the package adds no rule of its own, and here `loomcli` adds one.
Deleting the assertion would let a halt seam switch to the unstamped call with no kept test failing.

### [MEDIUM] burlerengine's pure function cannot keep today's order as stated

**Location:** `_lym/discussion/decision-record.md#D2`

**Issue:** `auditFixRound` runs today only for a done fixer under a fan, and it logs warnings and sets `Forks` and `Warnings`.
Handing its error in as a fact up front changes that.
`keepAssistReports` runs before the outcome branch, which a single "read due next" cannot express.
The `errors.Is` classification into booleans stays in the caller, where no row reaches it.

### [MEDIUM] D6's `--slug` statement is false

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** `reportKeeps` filters by slug before `latest` is filled (`internal/gatecli/report.go:177-178`, `269-270`, `328-333`).
The record cites `--slug keeps one slug's records` as its pin, which says the opposite of its claim.
The match on `measured` and `host` still works.

### [LOW] The D2 criteria ask every branch of each table

**Location:** `_lym/discussion/decision-record.md#Acceptance criteria`

**Issue:** "Reaches every branch" asks for a row per branch, and the test-economy rule admits a row of its own only for a case that broke before or guards something critical.

### [LOW] The stencilpins step's seed and the file that goes are unspecified

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** The pre-bootstrap flow seeds through a helper that writes no pins, so a step placed after it reads none.
"The `stencilpins` file and its test go" can be read as the production file, which D2 says does not change, or as the kept tier0 test file.

## Rejected

- Walkthrough finding 5's point that D6 sets no read timing is part of F14's fix rather than a defect of its own.
- The walkthrough's verdict that deleting the setup-screen exclusion's tests loses nothing holds only for that one case. Today's single-fixer requirements-unmet row (`fix_test.go:315`) does test the caller's classification, so F13 keeps the classification reached by a flow.
