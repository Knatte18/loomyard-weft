---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-notice.md:10
    summary: "The forgotten-draft notice tells the orch to release a draft action at every autonomy level, while the settlement table's release-draft row gives that step to the operator at halts; this breaks PATTERN-autonomy-table."
    fix: "Two edits. (1) In contracts/stencils/autonomy/autonomy-kind-notice.md, reword the last two lines so the release follows the table: a `[dobby action]` line about a draft names an action that waits for nothing but its release; who releases it is what the `release-draft` row of the table `lym beam autonomy` prints says; where that row gives the orch the release, release it with the line's command once nothing in its entry holds it back; where the row or the line leaves it to the operator, leave the release to them. Name no level. (2) In internal/dobbyengine/actionreports.go, actionNoticeLine, change the non-operator_release text so it does not hand the step to the orch: `way forward: whoever the release-draft row of lym beam autonomy names releases it with <command>`, keeping the command from actionReleaseCommand. The ForgottenDraft row of actionreports_test.go asserts `lym board set-status`, which stays in the line. Leave the instruction for a failed action as it is: D8 gives that release to the orch, and the row covers drafts only."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/actionreports.go:114
    summary: "The one-hour actionNewsAge cut-off, which no goal point asks for, marks a failed action as told without sending the orch line or the operator_release knock-off, for example when StartNext fails an action late in a tick and the dobby is down for over an hour before the next one."
    fix: "Apply the cut-off to done actions only, since a failed one still holds what waits on it until someone acts: in tellAction set `old := report.Status == boardengine.StatusDone && now.Sub(report.Settled) > actionNewsAge`, and drop the IsZero check, as a done action always has a settling time. Reword the comment of actionNewsAge to say that an older done action is no news and that a failed one is always told. In actionreports_test.go, the row AnActionSettledLongAgoIsNoNews now pins the drop of a failed action: build it from report(\"done\", ...) with the same two-hour offset and still expect no line, and give the FailedOfAnOperatorsScript row the two-hour offset so it also shows that an old failure is told. Unverified: that the changed rows fail once the cut-off is broken; check it by breaking each condition once. Update the matching sentence of the package doc if it names an age."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/actionengine/runner.go:131
    summary: "On Windows a stop that lands after the first heedStop but before holdJob finds no job to end, reports success, and leaves a runner that may queue for and hold both locks until the second heedStop."
    fix: "In attempt.steps, put a.holdJob ahead of the first a.heedStop, so the list opens a.holdJob, a.heedStop, a.takeLandLock. A stop before the job exists is then caught by the heedStop that follows, and a later stop ends the job. HoldNamedJob does nothing off Windows (internal/proc/namedjob_other.go), so Linux is unchanged."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/actionengine/keeper.go:106
    summary: "outcomeOf reads the script's settings before the 30-minute bound applies, so an action.yaml that does not load keeps a recorded success unsettled past the bound D5 sets, and holds every later action."
    fix: "Add `facts.sinceEnd < reexecBound` to the condition of the if that reads k.Settings in outcomeOf. Past the bound the settings are then not read, awaitsReexec stays false and judge settles the success as done. No new test is needed."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/actionguard.go:179
    summary: "Three refusals about a running action (lines 179, 277 and 316) still give waiting for the script as the only way forward, although this change adds the verb that ends a hanging one."
    fix: "In each of the three messages, extend the way forward after `wait until its script has ended` with `, or have the operator or an orch end it with lym action stop <slug>`, the command in backquotes and the slug filled in from the same variable the message already prints. A search of the test files found none that asserts the present wording."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-action-operator-release.md:2
    summary: "The closing rule for an operator_release script asks the orch to report the cause so the operator can decide, but names no place for it, while the frame around it says not to relay the item to the operator."
    fix: "Reword line 2 to say where the cause goes, in terms of the report the frame already asks for: `Take no release step. Name the cause you found in your report of this item, without any of the script's output, so that they can decide on the release.` Keep line 1, and leave putsStepToOperator as it is, since the dobby's own knock-off has already reached the operator."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: PATTERN.md:49
    summary: "The index entry PATTERN-action-scripts speaks only of running a script, while its background now also holds the rules for stopping a running action and for reporting one."
    fix: "Add the two rules in a few words to the entry in PATTERN.md, such as `only lym action stop ends a running one, and the dobby reports each state once`, and make the same change to the summary paragraph under the title of pattern/PATTERN-action-scripts.md, which repeats the entry. Unverified: how much room the headroom check in internal/pattern leaves for a longer entry; if it leaves none, shorten the entry's present text to fit."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/actioncli/stop.go:54
    summary: "A second stop prints the present caller as stopped_by, while the record keeps the first caller and the action settles under that name."
    fix: "Remove the stopped_by key from the map stopCommand prints. The hubevents import stays in use through hubevents.ActorOperator in stopAction."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/actionengine/keeper.go:244
    summary: "The start line and its hub event say the action started its script, but at that point only the runner has started; a run that gives way is then followed by a line saying it did not start its script."
    fix: "In the last return of StartNext, reword Line to `action %s started the run %s of its script %s`, with the arguments action.Slug, runID, action.Script. A search of the test files found none that asserts the present wording."
---

# Code review, round 1

The change builds every goal point of the board entry.
One finding blocks it: the notice about a forgotten draft gives the orch a step that the settlement table may leave to the operator.

I read the full diff with the code around it.
I ran the tier0 tests of eight changed packages, `internal/actionengine`, `actioncli`, `dobbyengine`, `relayengine`, `selfexec`, `hibernateengine`, `actionconfig` and `hubevents`, and the tier1 flow of `internal/actioncli`.
All passed, with two tier0 tests skipped.
Nothing was run on Windows; the Windows paths were judged by reading.

### [BLOCKING] The forgotten-draft notice bypasses the settlement table

**Location:** `contracts/stencils/autonomy/autonomy-kind-notice.md:10`, with `internal/dobbyengine/actionreports.go:150`

**Issue:** The stencil tells the orch to "release it as the line says once nothing in its entry holds it back, unless the line leaves that to the operator".
The line leaves it to the operator only for an `operator_release` script.
The `release-draft` row in `internal/stopclass/actions.go:188` covers "a draft action whose script does not leave the release to the operator", with the operator at `halts` and the orch at `full`.
`PATTERN-autonomy-table` says that table alone decides who takes a step.
The relay sends the notice at every level, so at `halts` the orch is told to take the operator's step.
D8 asks for one line per episode and does not change who releases.

### [MEDIUM] A failed action can go unreported after an hour

**Location:** `internal/dobbyengine/actionreports.go:114`

**Issue:** An action the dobby has no memory of, and that settled more than an hour ago, is recorded as told with nothing sent.
`StartNext` can fail an action after the tick's report step, for a script gone from the config or a runner that did not launch.
If the dobby or the machine then stops for over an hour, both the orch line and the knock-off are lost, and what waits on the action waits in silence.
D8 names no age limit.
The cut-off has a purpose for old `done` actions after an upgrade or a takeover, so the fix keeps it there.
Two lenses reported this.

### [LOW] On Windows a stop can miss a runner that has not yet taken its job

**Location:** `internal/actionengine/runner.go:131`

**Issue:** The runner reads the mark, then takes its named job.
A stop between the two finds no job, and `runproc.EndRecord` signals nothing on Windows, so the verb reports success.
The script never runs, since the second read catches the mark, but the runner can wait for and hold both locks until then.

### [LOW] An unreadable config holds a success past its 30 minutes

**Location:** `internal/actionengine/keeper.go:106`

**Issue:** While the dobby runs another binary than the installed one, `outcomeOf` reads the script's settings and returns any error before the bound is judged.
The action then stays `running` for as long as the config does not load, although D5 settles it once 30 minutes have passed.

### [LOW] Refusals about a running action do not name the stop

**Location:** `internal/boardengine/actionguard.go:179`

**Issue:** Lines 179, 277 and 316 say only to wait until the script has ended.
For a hanging script, the case D10 exists for, waiting does not help.

### [LOW] The operator variant asks for a report with no place to make it

**Location:** `contracts/stencils/autonomy/autonomy-action-operator-release.md:2`

**Issue:** The text asks the orch to report the cause so that the operator can decide.
The frame in `autonomy-verdict-orch.md` says "Do not relay it to the operator, unless the rules below make it a knock-off", and this variant renders no channel.

### [NIT] The PATTERN index entry leaves out the stop and the reports

**Location:** `PATTERN.md:49`

**Issue:** The background file gains rules for stopping and reporting an action, and the entry that points to it still names only the running of a script.

### [NIT] A repeated stop names the wrong caller

**Location:** `internal/actioncli/stop.go:54`

**Issue:** `Stop` keeps the first caller's mark, but the output names the present one.
After an orch's stop that did not end every process, the operator's retry prints `operator`, and the action settles as stopped by the orch.

### [NIT] The start line claims more than has happened

**Location:** `internal/actionengine/keeper.go:244`

**Issue:** `StartNext` launches a runner that still has to take two locks and level the prime.
The log and the hub event say the script has started, and a run that gives way then reads as contradicting itself.

## Focus answers

- **Stop mark against the runner:** the mark is read before the script, and under the record's lock with every outcome. A stop before the claim is met by the first read. F3 is the one gap.
- **`lym action stop`:** it refuses a recorded outcome, another machine's entry and a run's agent, and writes the mark before it ends anything. On Windows it ends the named job of that run alone.
- **Settling rows:** every D5 row is decided as stated, and liveness is read before the outcome.
- **`replaces_lym`:** the comparison is one reading against the binary recorded at the dobby's start, and the 30 minutes count from the recorded success. F4 is the one gap.
- **Report delivery:** each line is told once across ticks, restarts and failed posts, apart from F2. A crash between a post and the state write repeats a line, and one between the settling write and its event loses the event.
- **Report content:** the lines carry what D8 names, and no script output reaches a knock-off or a hub event. F1 and F6 concern the stencils.
- **Wait reason:** hibernate and a hub pause share one confirmation, and it names the action only while a live runner's record holds the land lock.
- **Tests:** each acceptance criterion that asks for a test has one, and the changed assertions still check what they say.

## Rejected

- **A land lock named for an action that has just freed it:** a run that gives way frees its locks before it records its result, so a landing could take the lock while the record still claims it. The window is the time of one record write, and the only effect is one wait reason.
- **`reexecFailed` is never cleared:** a second install after a failed re-exec settles at once. D5 asks for exactly that after a failed re-exec, and the report asks for the restart.
- **The wait reason comes last among several:** a busy session or a network operation is named before the land lock. That order existed before this change, and the action is named whenever the lock is what holds the pause.
- **No test of the refusal on another machine:** the record marks that criterion as one for review, and `stoppable` was read and is right.
- **A crash between the settling write and its hub event loses the event:** the event record is best effort by `PATTERN-hub-events`, and the board keeps the outcome.
- **A separate finding for the unreported failure of `StartNext`:** the code-correctness lens reported it beside the code-scope lens; it is the same defect as F2.
