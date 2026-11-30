---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/dependencyawait.go#realign
    summary: "A crash after recordEntries writes the realigned mark to the working plan-ahead record, and before the decision verb commits, leaves Realigned set with no entry recorded; the re-entry trusts the working mark, skips step 6 and can settle to Done with the fixer's proposals lost, against D5's one-recording, no-lost-entries rule."
    fix: "In `realign` (internal/loomshed/dependencyawait.go), before skipping step 6 on `record.Realigned`, read the committed record through `p.deps.CommittedRecord`, as `unpark` already does for the park mark. When the committed record is absent or does not hold `Realigned`, clear the working mark through `UpdatePlanAhead` (Realigned false, RealignedTitles nil) and run `reAlignPlan` as for an unrealigned record. In `TestDependencyAwait_Call_ReAligns`, set `f.committed` to the seeded record in the row `a re-entry after the entries were recorded records none and goes on to the merged mark`, since that row seeds no committed record today. Add a row whose working record holds Realigned and titles while `f.committed` lacks them, asserting that the fixer runs once and the entries are recorded."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/dependencyawait.go#reAlignPlan
    summary: "The over-cap Stuck lives only in memory after its realigned mark is committed. An AlignTip or merged-mark error, a context ended at stuck, or a crash loses it. The re-entry then routes, and with a clean gate and no amendment record it settles and is Done, never naming the report as D7 requires."
    fix: "Commit the over-cap outcome with the realigned mark: add a tolerant key to `PlanAheadRecord` (internal/loomshed/aheadcheck.go), such as `realign_over_cap`, holding the report path, and set it in `reAlignPlan`'s over-cap mark. In `realign`, after step 7, whenever that key is set, check `cancelErr` first. Then clear the key in its own `p.mark` commit and return the over-cap Stuck naming the stored path. A re-entry over a record that still holds the key, after an AlignTip or merged-mark error or a cancel, so returns the over-cap Stuck instead of routing. The resume after a shown over-cap Stuck finds the key cleared and routes as D7 says. Add a `TestDependencyAwait_Call_Stucks` row in which AlignTip fails once after the over-cap mark, and the next call returns the over-cap Stuck naming the report rather than Done."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadwiring.go#recordAheadAlignEntries
    summary: "No test reaches the real recording. Nothing pins that its commit carries the plan-ahead record beside the entries (D5 step 6), that a refusal envelope is decoded into the text the row's Stuck quotes, or that the strandless call passes decisionCallerRefusal. The loomshed fake commits the mark itself."
    fix: "Add a tier 1 test in internal/loomcli beside `aheadwiring_integration_test.go`, which already builds a hub through hubforge. Over a run with an approved plan and a working plan-ahead record holding the realigned mark, call `recordAheadAlignEntries` with two entries. Assert that HEAD's commit holds the decision record's `(ahead-align, <date>)` headings, the amendment record's two titles and the plan-ahead record's realigned mark. Add a second case over a plan that is not approved, asserting that the call returns the verb's refusal text and commits nothing. Unverified: that the existing fixture in that file can seed an approved plan; extend its setup if it cannot."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shedrecipe/entries_dependencyawait_test.go
    summary: "No test reaches fillRealignSeams. The D7 from tip (TaskBase, falling back to MergedTip), the finding and entry conversions, SkipAheadSnapshots on the plan gate, and the SnapshotsDir, LandingCommits and PlanIndex refusals have no row."
    fix: "Add tier 0 rows in internal/shedrecipe/entries_dependencyawait_test.go (package shedrecipe, so it can call `fillRealignSeams` directly). Write a merge record with a known `TaskBase` at the env's `Landing.MergeRecordPath`, set a `LandingCommits` stub that records its `from` argument, call the filled `Realign`, and assert that `from` equals the TaskBase. The run then fails at `RunAheadAlign`'s nil-seat-runner error, which the row expects. Add rows for an empty `SnapshotsDir` and a nil `PlanIndex`, asserting each refusal names its field."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go
    summary: "The D5 criterion is not tested: the re-capture passes through the detached child and in process with the local parent behind origin, and Drift-Await then finds the capture's head equal to HEAD. TestRecapture fakes HEAD equal to the branch point by construction, and the summary's To check admits the gap."
    fix: "Add a tier 1 test beside `TestAheadAwait_OverRealHub` in internal/loomcli/aheadawait_integration_test.go. On a hub where a dependency landed on origin and the local parent branch lags origin, drive Dependency-Await through the merge and `driftengine.Recapture` over the loom drift wiring (`pairMergeBase` for the branch point). Assert that the capture's precondition passes with HEAD on the merged tip and that the capture record's head equals HEAD. Unverified: that a tier 1 hub fixture can run the capture command without a real profile suite; if it cannot, record the gap with the parent as a `No test seam` entry instead."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/landingshed/aheadalign_test.go#TestRunAheadAlign
    summary: "The D5 criterion that Dependency-Await keeps its fixer attempts apart from Parent-Align's has no reaching row: no test seeds a Parent-Align attempt record and checks the ahead-align run neither reads nor spends it."
    fix: "Add a subtest to `TestRunAheadAlign` that writes `FixerAttemptsPath(f.deps.RecordsDir, \"Parent-Align\")` with Spent 2 before the run. Assert that the run's gate gets `aheadAlignTurns` attempts and that the Parent-Align record still reads Spent 2 afterwards."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomshed/dependencyawait_test.go#TestPlanGateFindings
    summary: "Only PlanGateFindings' unparsed-plan branch is tested. Dropping informational findings, which decides Done against Stuck at step 8, carrying a finding's card, F-numbering over several findings and the PathError return have no row."
    fix: "Make `TestPlanGateFindings` table-driven and add rows over a parsed plan whose `ValidatePlan` gives one blocking finding naming a card and one informational finding. Assert exactly one finding, ID F1, carrying the card. Add a row with no plan directory, asserting an error. Unverified: which existing loomshed test fixture writes a minimal valid plan with a card; reuse the plan gate tests' fixture in internal/loomshed if one exists."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedrecipe/entries_dependencyawait.go#fillRealignSeams
    summary: "The Realign seam discards ReadMergeRecord's found value and falls back to MergedTip when TaskBase is empty. The fixer is then told an empty range and that each dependency has none in the range, a false account of what landed."
    fix: "In the `Realign` closure of `fillRealignSeams`, keep `found` from `landingshed.ReadMergeRecord`. When the record is absent or its `TaskBase` is empty, return an error naming the merge record path and the missing task base, with a way forward. Drop the silent `from = request.MergedTip` fallback. Add a row to the test F4 adds, asserting the error."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/dependencyawait.go#reAlignPlan
    summary: "An attempt record that does not decode reaches reAlignPlan as a Failure that already names its own way forward (remove the file). reAlignPlan appends a second way forward, resume, which fails the same way until the file is removed."
    fix: "Add a `Halt string` field to `landingshed.AheadAlignOutcome` and `loomshed.RealignProposal` for a reason that names its own way forward. In `RunAheadAlign`, put `readRowAttempts`' reason there instead of in `Failure`, have the `Realign` seam copy it, and have `reAlignPlan` return a non-empty `Halt` unchanged as its stop."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftcli/cli.go:95
    summary: "The Long help of lym drift capture (cli.go:95-96) and of lym drift defer (cli.go:336-337) still lists only Drift-Baseline and Drift-Await, though the diff admits a capture at a running Dependency-Await and both verbs at its capture halt, the ways forward that halt names."
    fix: "In internal/driftcli/cli.go, change the capture `Long` text to read that it runs at Drift-Baseline or Dependency-Await, or at a Drift-Await halt. Change the defer `Long` text to list a Drift-Baseline or Dependency-Await capture halt."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/landingshed/aheadalign_test.go#TestRunAheadAlign
    summary: "RunAheadAlign's archive of a stale report, a call over a partly spent record (Spent 1 giving two attempts) and an attempt record that does not decode have no row."
    fix: "Add subtests to `TestRunAheadAlign`. First, a report file left at the report path before the run, with the first turn writing nothing: assert that the stale file was renamed with a timestamp suffix and the first check fails. Second, a record with Spent 1: assert the gate's Attempts is 2 and the record reaches `aheadAlignTurns`. Third, a record file holding invalid JSON: assert a Failure naming the file."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/driftengine/recapture_test.go#TestRecapture
    summary: "These Recapture paths have no row: a failed in-process capture, a passed record whose head is not the tip, a cfg.Step refusal, a RunCapture error, and a failed drift-directory commit joined with the error."
    fix: "Add `TestRecapture` rows. First, a breakaway refusal whose `runRecord` is failed: a capture halt naming the record's reason. Second, a child record passed on another head: a capture halt naming that head. Third, a `RunCapture` error: the error returned and the drift directory committed once. Fourth, a commit seam that fails: an error naming the drift records commit."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomshed/dependencyawait_test.go#TestDependencyAwait_Call_Stucks
    summary: "A RecordRealign that returns an error rather than a refusal has no row. Nothing checks that the realigned mark is put back and the error wrapped."
    fix: "Give the `awaitFixture` a `recordErr` field that the `RecordRealign` fake returns. Add a test, beside the Stucks table since it ends in an error and not a Stuck, asserting that `Call` returns an error wrapping it and that the working record holds neither `Realigned` nor titles."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomshed/dependencyawait_test.go#TestDependencyAwait_Call_Stucks
    summary: "The D5 criterion that the lym loom resume after lym drift capture or lym drift defer at the capture halt goes on to step 5 has no row-level test. The refused re-capture row stops at the Stuck."
    fix: "Extend the `a refused re-capture` row's check: set `f.recaptureReason` to empty, call the row again, and assert that the plan gate ran once and the call did not end on the capture halt."
---

### [MEDIUM] A crash between the realigned mark's write and the entries' commit loses the entries

**Location:** internal/loomshed/dependencyawait.go#realign

**Issue:** `recordEntries` writes `Realigned` and the titles to the working plan-ahead record before `RecordRealign` runs the decision verb, whose commit carries the mark. If the process dies in between, the working file holds `Realigned` with no entry recorded. The re-entry reads the working file, skips step 6, commits the merged mark and routes, so the fixer's proposals are dropped with no notice. The committed record still tells the two states apart, but nothing reads it here.

### [MEDIUM] The over-cap Stuck is lost on an error, cancel or crash after its mark

**Location:** internal/loomshed/dependencyawait.go#reAlignPlan

**Issue:** The committed over-cap mark is the same as the no-entry mark (`Realigned` with no titles), and the over-cap reason lives only in memory until `stuck` returns. Several failures lose it: an `AlignTip` or merged-mark failure, a cancelled context at `stuck`, or a crash before the status write. The re-entry then reaches `route`, which on a clean gate settles, clears `ahead_of` and is Done. The parent never sees the report path or the warning that the proposals were dropped.

### [MEDIUM] recordAheadAlignEntries, the real recording, has no test

**Location:** internal/loomcli/aheadwiring.go#recordAheadAlignEntries

**Issue:** The loomshed tests drive a fake `RecordRealign` that commits the mark itself. So the requirement that the plan-ahead record shares the entries' commit is pinned only by the fake's own contract. The refusal decode and the strandless caller path are pinned nowhere.

### [MEDIUM] fillRealignSeams has no test

**Location:** internal/shedrecipe/entries_dependencyawait_test.go

**Issue:** No test pins D7's range start (the merge record's `TaskBase`), the conversions between the loomshed and landingshed types, `SkipAheadSnapshots` on the plan gate, or the seams' refusals.

### [MEDIUM] The real-hub re-capture criterion is not tested

**Location:** internal/loomcli/aheadawait_integration_test.go

**Issue:** The decision record's D5 criteria ask that the re-capture pass both through the detached child and in this process, with the local parent behind origin, and that Drift-Await then finds the capture's head equal to HEAD. Every re-capture test fakes HEAD equal to the branch point.

### [MEDIUM] Keeping the fixer attempts apart from Parent-Align's is not tested

**Location:** internal/landingshed/aheadalign_test.go#TestRunAheadAlign

**Issue:** A D5 acceptance criterion names it. No row seeds Parent-Align's attempt record and shows the ahead-align run leaves it alone.

### [MEDIUM] PlanGateFindings' informational filter is not tested

**Location:** internal/loomshed/dependencyawait_test.go#TestPlanGateFindings

**Issue:** Whether an informational finding counts decides whether step 8 is Done or Stuck. Only the unparsed-plan branch has a row.

### [LOW] The Realign seam silently gives the fixer an empty range

**Location:** internal/shedrecipe/entries_dependencyawait.go#fillRealignSeams

**Issue:** With no merge record, or an empty `TaskBase`, `from` falls back to the merged tip. The fixer is then told that no dependency landed anything in the range.

### [LOW] An undecodable attempt record gets a second, failing way forward

**Location:** internal/loomshed/dependencyawait.go#reAlignPlan

**Issue:** The Stuck text carries the attempt record's own way forward (remove the file) and then appends resume, which fails the same way.

### [LOW] The drift capture and defer help text omits Dependency-Await

**Location:** internal/driftcli/cli.go:95

**Issue:** The operator-facing help of both verbs disagrees with the rows the diff now admits them at.

### [LOW] Some RunAheadAlign paths are not tested

**Location:** internal/landingshed/aheadalign_test.go#TestRunAheadAlign

**Issue:** Untested: the stale-report archive, a resume over partly spent turns, and an undecodable attempt record.

### [LOW] Some Recapture paths are not tested

**Location:** internal/driftengine/recapture_test.go#TestRecapture

**Issue:** Untested: a failed in-process capture, a passed capture off the tip, `RunCapture` errors and commit failures.

### [LOW] A RecordRealign error is not tested

**Location:** internal/loomshed/dependencyawait_test.go#TestDependencyAwait_Call_Stucks

**Issue:** The error branch of `recordEntries`, which puts the mark back, has no row.

### [LOW] The resume after the capture halt is not tested at the row

**Location:** internal/loomshed/dependencyawait_test.go#TestDependencyAwait_Call_Stucks

**Issue:** A D5 criterion says the resume after `lym drift capture` or `lym drift defer` goes on to step 5. No row resumes past the halt.

## Rejected

- code-scope F1, the `Cards:` sentence appended to each recorded decision: not unrequested scope. D7 has each entry name the cards it changes and has Plan-Review check that some card carries an entry that names none. Writing the card names into the recorded entry keeps that naming in the record Plan-Review reads.
- The acceptance criteria name Tier1 while the row, fixer, parser and cap tests are tier 0: PATTERN-test-speed requires the lowest tier that fits, and the constraint wins over the criterion's tier label.
- The unreadable-snapshot Stuck has no row in `TestDependencyAwait_Call_Stucks`: that Stuck belongs to Ahead-Check, which another task built, and it keeps its own tests. This diff adds no such Stuck.
- The Merge danger door `two-way`: the plan-ahead record gains a key under tolerant parsing. The `(ahead-align, <date>)` heading parses under `ParseAddedDecisions`, which takes any non-empty author. The new config key only adds a setting. No record another binary reads is made unreadable, and nothing is pushed outward.
