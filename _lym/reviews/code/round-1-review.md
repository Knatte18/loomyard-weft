---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: PATTERN.md:45
    summary: The PATTERN-loom-core line in PATTERN.md, and the opening line of pattern/PATTERN-loom-core.md, are not the text the record's PATTERN changes declare, and the declared text does not fit under the overview headroom line.
    fix: "Defer to the run's parent, who settles which of these holds. (a) Land the declared text word for word at PATTERN.md:45 and pattern/PATTERN-loom-core.md:3: \"Deciding a loom verb: a rule `loomcli` decides lives in `loomcore` as a function over facts the verb read, tested as tier0 rows; `loomcli` keeps reads and effects, tested by broad flow tests through exported verbs on shared hub templates, never by a test of a core row's rule.\" That text is 276 characters, under MaxEntryTextChars 280. With it the overview grows from 15,558 to 15,644 bytes, past HeadroomBytes of 15,564 (internal/pattern/check.go:16-19). At least 80 more bytes must then come out of other entries' rule text, and no decision licenses cutting any entry, so the parent must name which. (b) The parent rules that the landed wording stands in place of the declared text. A commit then carries a Pattern-Departure trailer naming PATTERN-loom-core and the headroom line, and the change description states the departure."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/recordsfamily_beam_test.go:60
    summary: MarkBeamDropsTheAccountsTheBeamForkedWith writes the account-free beam.yaml itself before MarkBeam runs. A MarkBeam that dropped no account key would still pass, against the subtest's name and its comment.
    fix: "In MarkBeamDropsTheAccountsTheBeamForkedWith, delete the writeConfigFile(t, worktreeFile, \"max_runs: 3\\n\") call at line 60 and the worktreeFile variable at line 59. MarkBeam then runs on the beam.yaml the pair forked with, which still holds account: A and task_account: B, as at the review base. The assertions at lines 70-80 then prove the drop and its commit. The removal-left-uncommitted case then has no step, so delete comment line 55. Or restore the base's recordsHaltedPair pair and its MarkBeam block, and set builderCallCap to the count the scan then finds. Unverified: that the subtest fails once MarkBeam's drop is broken; the base ran the same order and asserted the same values."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: PATTERN.md:52
    summary: The diff rewrites four other PATTERN entries' rule text, which no decision names, to stay under the headroom line. The PATTERN-hub-events line, and the opening line of its background, drop "and dobby", while the background body still has dobby record events.
    fix: "Leave the four rewrites (PATTERN.md:35, 52, 64, 72 and pattern/PATTERN-hub-events.md:3) in place, and defer to the run's parent with F1, since both settle how the overview makes room for D11's line. Restoring \"and dobby\" alone adds 10 bytes and puts the overview at 15,568, past HeadroomBytes 15,564. The parent either accepts the rewrites, in which case a commit carries a Pattern-Departure trailer naming the four entries and the headroom line, or names other room and asks for the original texts back."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/recordsfamily_pairhub_test.go#recordsCommitStatusSeamSteps
    summary: "The records family dropped two kinds of step that D6 keeps and no other test pins: a transition commit while a records cherry-pick is in progress, and the archive rename committed as an addition and a deletion. No measured over-bar figure licenses either drop under D10."
    fix: "In recordsCommitStatusSeamSteps, restore from the review base 8e23250 the subtest RecordsCherryPickInProgressCommitsTheTransition, with its helpers startStoppedCherryPickInRecords and runGitAllowingFailure in recordsfamily_helpers_test.go. Place it after MidMergeSkipsWithoutTouchingTheMerge, which now aborts its merge. Also restore ArchiveRenameCommitsAdditionAndDeletion, right after the merged RoundRecordFrictionNoteAndDriveReportAreCommitted step, which commits round-1-review.md. Inline its statusOnly check as a comparison of headChangedFiles() with filepath.ToSlash(statusRel). Set builderCallCap to the count the scan then finds. Measure records with lym gate test --tier 1 ./internal/loomcli -- -run 'TestRecordsFamily_|TestDecisionAdd_ArrasRun|TestSeedAndCommitBootstrap_'. If it passes 700 git calls, D10 has the family drop another step of its own rather than raise the bar; the commit message and the change description name the step and the figure. Update the change description's claim that the hub tests keep the steps needing a real commit, and its To check by hand items, to match. Unverified: that each restored step fails once the behaviour it pins breaks; each ran at the base with the same assertions."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/pusher_integration_test.go:20
    summary: TestPusherDeps_BoardPushCommitsTheBoardWrite stays serial with no reason given. The diff removed its t.Setenv of BOARD_SKIP_PUSH, which was the stated reason.
    fix: "Add t.Parallel() after tiergate.Require(t, 1) in TestPusherDeps_BoardPushCommitsTheBoardWrite, and change the file header's \"serially\" to drop the word. gitkit.AllowHTTPTransport only sets git config in the hub copy, and the test sets no environment variable. Unverified: that deps.Push reads no environment that a serial test of the package sets at the same time. Go resumes parallel tests only after the serial top-level tests finish."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/parkwait.go:82
    summary: "pauseBeforeRetry's doc now explains the method through another named symbol, loomcore.ParkPause, which breaks the self-contained comment rule. start.go:51's changed comment does the same with \"(seedAndCommitBootstrap)\"."
    fix: "Replace parkwait.go:82 with \"// pauseBeforeRetry pauses before the next attempt for the current pause, cut to what is left of the cap, and doubles the pause after it up to parkWaitCeiling.\" At start.go:51, drop the trailing \" (seedAndCommitBootstrap)\" so the line ends \"llm by default.\""
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/recordsfamily_serial_test.go:285
    summary: The new doc line says Wire runs every recipe row. The cut is over the test table's rows, not recipe rows.
    fix: "Replace line 285 with \"// Wire runs every row of the table, and wireLightweight runs only its first.\""
---

### [BLOCKING] The declared PATTERN-loom-core text did not land

**Location:** PATTERN.md:45, and pattern/PATTERN-loom-core.md:3

**Issue:** The directive's declared changes list PATTERN-loom-core with the text "Deciding a loom verb: a rule `loomcli` decides lives in `loomcore` as a function over facts the verb read, tested as tier0 rows; `loomcli` keeps reads and effects, tested by broad flow tests through exported verbs on shared hub templates, never by a test of a core row's rule."
Both PATTERN.md and the background's opening line carry a shorter text that drops "on shared hub templates" and narrows "a core row's rule" to "a core rule".
No commit carries a Pattern-Departure trailer, and the change description does not name the departure.
The rubric makes an unlanded declared entry BLOCKING.
I measured the conflict that blocks a plain fix.
The base overview is 15,522 bytes and HEAD's is 15,558.
The declared line is 350 bytes against the landed line's 264, which would take the overview to 15,644, past the 15,564-byte headroom line in internal/pattern/check.go.
Landing the text therefore needs room that only the parent can license.

### [MEDIUM] The beam mark test no longer exercises the drop it names

**Location:** internal/loomcli/recordsfamily_beam_test.go:60

**Issue:** Line 60 writes `max_runs: 3` over the beam's beam.yaml before MarkBeam runs, so the account keys are gone before the call.
The OwnAccountFile assertions at lines 70-74 therefore pass whether or not MarkBeam drops anything.
The subtest's name and comment lines 52-54 claim the drop.
At the base, the first MarkBeam ran on the forked file holding both account keys.

### [MEDIUM] Four other PATTERN entries rewritten without a decision

**Location:** PATTERN.md:52

**Issue:** PATTERN-tent-git-writes, PATTERN-hub-events, PATTERN-shuttle-provider-seam and PATTERN-strand-broker get shorter rule text, so that D11's new line fits under the headroom line.
No decision or added entry names them, and no Pattern-Departure trailer explains them.
For three of them, the dropped detail still stands in the background (strand-broker:6, shuttle-provider-seam:32,78,105, tent-git-writes:4-5).
PATTERN-hub-events drops "and dobby" from the overview line and from the background's restated opening line.
The background body still has a dobby record and post events (lines 35 and 58).
The overview now reads narrower than the rule.
The fix is tied to F1's room question, so it goes to the parent.

### [MEDIUM] Records family drops real-git steps D6 keeps

**Location:** internal/loomcli/recordsfamily_pairhub_test.go#recordsCommitStatusSeamSteps

**Issue:** D6 says the records family keeps "the steps that need a real commit, rename detection or a merge base".
The diff drops two steps of that kind.
`RecordsCherryPickInProgressCommitsTheTransition` drives a real transition commit while a cherry-pick is in progress.
The change description's To check by hand admits that no fabricengine test pins this reading, and my grep found no MergeStateActive or cherry-pick test in fabricengine or fabriccore.
The two archive-rename steps assert, under `--no-renames`, that a renamed round record and a renamed friction directory commit as an addition and a deletion.
Commit 1ec1e3c gives the commit pathspec as the reason but no measured figure.
The family's stated 696 git calls sits just under its 700 bar, so D10 may license a further drop, but only with the measured figure stated.
The change description's line that the hub tests keep the steps needing a real commit contradicts both drops.

### [LOW] A serial pusher test with no stated reason

**Location:** internal/loomcli/pusher_integration_test.go:20

**Issue:** The diff removed the BOARD_SKIP_PUSH step and its doc line "It is not parallel: it sets BOARD_SKIP_PUSH, which is process-global state."
The test still has no t.Parallel().
golang-testing asks that a non-parallel test say why.

### [NIT] Changed comments explain the code through other named symbols

**Location:** internal/loomcli/parkwait.go:82

**Issue:** "as loomcore.ParkPause schedules it" and start.go:51's "(seedAndCommitBootstrap)" each state the behaviour through another symbol.
The scribe comment rule calls for a self-contained comment.

### [NIT] "recipe row" misnames the table rows

**Location:** internal/loomcli/recordsfamily_serial_test.go:285

**Issue:** The wirings loop runs `tests[:w.rows]`, a prefix of the test table, not of a recipe's rows.

## Rejected

- code-scope finding 2 (await and parked-run real-merge steps dropped): each dropped step's merge is still driven by a kept step:
  - the Ahead-Await merge and settle by TestAwait_AheadAwaitMergesAndSettlesOverARealHub;
  - the Dependency-Await merge after a resume-parked pass by TestAwait_ParkedRunMergesTheParentOnceItsDependencyLands;
  - the capture after a merge by awaitRecaptureSteps.

  What set the dropped steps apart is a rule of another package, which D9 tests there: unpark on Stuck and settle after a goto (loomshed), and the in-process capture when a detached start is refused (driftengine.Recapture). D7 keeps steps that need a real merge, and these need none of their own.
- The history rows in code-scope finding 1 (AReplaceAfterAnEarlierReplaceIsRead, AnEmptySinceHeadAdmitsAnyReplace, NoReplaceIsAfterTheTip): replacedDecisionRecord (driftwiring.go:350-380) takes the same after-since path for since=older as for the kept since=plain row, and the same not-after path for since=tip as for the kept since=newest row. That makes two of the three duplicates under test economy. The empty-since row is one wiring branch, with nothing critical behind it.
- The other items of code-scope finding 1:
  - LockedIndexFailsTheCommit is a single error branch of seedDiscussedRecord, which test economy leaves to broad tests.
  - The origin-untouched assertions still stand in OrdinaryPathCommitsTheTransitionLocallyAndLeavesOriginUntouched.
  - The later-mark MarkBeam case is a single case with nothing critical behind it.
- code-affected-set's open question on builderCallCap: the handler counted 232 hubforge and gitkit call sites in internal/loomcli's test files. Four of them are the exempt HermeticGitEnv, which leaves 228, the cap.
- Merge danger and figures: the package's tier1 latest in `lym gate report`'s package_costs reads 7,897 git calls and 7,904 processes, measured 2026-12-18, which matches the change description. The two-way door holds, since the diff changes no record format, config meaning or outward push.
