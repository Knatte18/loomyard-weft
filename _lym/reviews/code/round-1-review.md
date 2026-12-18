---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/verifygate.go#verifyFailureFindings
    summary: The fix row's cost-baseline halt carries no measured or allowed counts, which the Idea asks for; the real BudgetStop names package import paths only, and the test passes on a made-up reason that production never emits.
    fix: "The halt reason is the first paragraph of verifyFailureFindings, and its BudgetOnly arm renders res.BudgetStop(), whose BudgetFindings holds only the import paths that gateslot.FindBudgetFindings reads off the `budget findings: ` line (gateslot/budgetrecord.go:207-215). The counts sit only on the `gate test: budget finding: ` lines that CostFindingLine and BudgetFindingLine write (budgetrecord.go:144-169). (1) In internal/gateslot/budgetrecord.go, add an exported reader beside FindBudgetFindings, such as `BudgetFindingLines(log string) []string`. It returns each line whose left-trimmed text opens with budgetFindingPrefix, with that prefix and the line's `; way forward: ...` tail cut off, so each entry reads like `<run> <package> rose past its cost baseline on <host>: git calls 2845 over a baseline of 2194 and N allowed`. No exported reader of those lines exists today; budgetFindingPrefix is unexported, and only WithoutBudgetLines and runlog.go read it. (2) In the BudgetOnly arm of verifyFailureFindings (internal/loomshed/verifygate.go), the log is already read at the top of the function: join those lines with \"; \" and place them in the first paragraph, after the BudgetStop clause and before the way forward, so terminalGateStop keeps them. (3) In internal/shedadapters/burlerfix_test.go, rebuild the `budgetStop` constant on the shape that arm now renders: the stop clause naming an import path such as github.com/Knatte18/loomyard/internal/landingshed, then the counts clause, then BudgetAdvice's full way forward, which opens with \"send the run back to cut each named package's tests\". Write it as a literal, not by calling the code. (4) In _lym/landing/summary.md, the claim that the halt's reason carries \"the package, its measured and allowed counts\" holds only once (1)-(2) land; keep it then, or drop it if they do not. Unverified: whether a time-budget finding line, which has no allowed count, needs a different clause; BudgetFindingLine names the measured seconds and the budget."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/shedadapters/burlerfix.go#wayForward
    summary: The Idea's second point, that every halt's way forward names the verb serving the run, is not built; wayForward still names `lym loom goto`, which a batten-driven run refuses, and the new halt's resume clause names no verb at all.
    fix: "The fix row's refusals at burlerfix.go:292 (round N has no accepted review, the halt the board entry quotes), :308 and :433 all end with wayForward(), which renders `lym loom goto --to <row>` then `lym loom resume`. The new halt reason at :480 says only \"a resume\". The record's Decisions section is empty and holds no deferral, so the summary's follow-up note does not license the gap. The repository already threads a per-driver way forward for budget halts: shedengine.Shed.BudgetWayForward, which internal/shedbuild/newshed.go:102 takes from its paths, set by internal/battencli/wire.go:1685 to `lym batten run <slug>` and by internal/loomcli/wiring.go:1607 to `lym loom resume`. Thread a goto and resume way forward the same way: let each driver supply both clauses. For batten, `lym shed goto <slug> --to <row>`, which the board entry reports works, and `lym batten run <slug>`. For loom, the current loom verbs. Pass them through shedrecipe's BurlerFix builder (internal/shedrecipe/entries_burler.go, the BurlerHalfDeps literal) into BurlerFixProducer. Use them in wayForward() and in the halt reason's resume clause at burlerfix.go:480. Add one row to the existing table test that builds the producer with a batten-style clause and asserts a refusal's suffix. Unverified: the field path from shedbuild's paths to shedrecipe.Env, since neither struct was read; find where Env is built for each driver."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/burlerfix.go:480
    summary: For an unjudged stop (runner crash, memory pressure, config refused, prebuilt lost), the halt reason says both that resuming runs the gate again and that a resume hands the fix to judgment; at this row a resume runs no gate.
    fix: "The first paragraph that terminalGateStop keeps comes from verifyFailureFindings' Unjudged arm, which says \"resuming it runs the gate again\". The suffix this diff appends says a resume \"hands the finished fix to judgment\", and Call at burlerfix.go:275-281 does exactly that, with no fix-gate run. Make the resume clause true for the stop. In fixedExit's terminal branch, tell an unjudged stop from a budget stop. A shared marker is not available: GateOutcome carries only the Reason text and no kind, which is unverified beyond shuttleengine/gate.go:170-200. One choice is to keep the round for a budget stop alone. For any other terminal stop, archive the fixer report alone with p.archiveReport, as reportFailureExit does, so a resume re-spawns the fixer over the same accepted review and its gate runs again, and say so in the reason. The other choice is to keep the round for both and replace the gate's resume sentence. Either way, the reason must state one effect of a resume, the one the code takes."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/burlerfix.go#terminalGateStop
    summary: terminalGateStop drops the `Full log:` paragraph, yet the kept budget paragraph sends the parent to each package's budget finding line in the output, which the halt no longer names; the findings file dies with the run directory.
    fix: "In terminalGateStop, or in the terminal branch of fixedExit that calls it, keep the log path. Find the `Full log: <path>` line in the reason's later paragraphs, which verifyFailureFindings writes as its own paragraph (internal/loomshed/verifygate.go, the `\\n\\nFull log: %s\\n` Fprintf). Append it to the one-line stop, such as `...; full log: <path>`. Extend the terminal row of TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound, whose fixture already carries `Full log: /logs/verify.log`, to expect the path in wantReason. Unverified: that the test fails once the path is dropped again; it should, since wantReason is compared whole."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/burlerengine/fix.go#checkGates
    summary: When the accepted review holds no fixer work, checkGates ignores GateResult.Terminal and spawns a fixer whose work is a stop that no rerun or fixer mends; the halt comes only after that session's own gate fails, against the Idea's halt at once.
    fix: "checkGates (internal/burlerengine/fix.go:246-261) folds every failing entry into gate findings, and Fix (fix.go:150-160) then spawns a fixer on them. Make checkGates report a terminal result apart, for example by returning the first terminal result's Findings as a separate value. Have Fix return a FixResult with Outcome OutcomeDone, no session, and Gate set to a GateOutcome with Passed false and Reason the terminal findings, so fixedExit's terminal branch halts with the round kept. Because the review held no work, the skipped-fixer report must be written first, as skipFix does, so roundComplete holds on resume. Add the case as a row in the burlerengine table test that already covers the skip path; that test was not read, so the row's home is unverified."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/burlerfix.go:477
    summary: A terminal verify result finalizes the fixer run before the later fixer-report gate entry runs, so the kept round can hold a report that never passed its gate, and a resume hands it to the Bouncer as complete.
    fix: "fixTable (internal/burlerengine/fix.go:90-95) appends the fixer-report entry after the verify entry. A terminal result finalizes at once (shuttleengine/gate.go:41-47), and roundComplete (internal/shedadapters/burler.go:49-58) checks only that the report exists. In fixedExit's terminal branch, before building the Halt, read roundFixerReportPath(p.runDir, round) and parse it with burlerengine.ParseFixerReport, as sendHandedFindings does. When it is missing or does not parse, call p.archiveReport(ctx, round, <reason naming the terminal stop>) so a resume re-spawns the fixer over the kept review, and say in the reason that a resume runs the fixer again. Add a row to the same table test with a DuringFix that writes an unparsable report."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/burlerfix.go:460
    summary: A cancellation seen after a fixer whose gate stopped terminally returns the cancel error before the Halt is built; the resume then hands the kept round to judgment and the stop is never reported.
    fix: "In fixedExit, when terminal is true, build and return the Halt pointer before the cancelErr check at burlerfix.go:460. The cancelErr call stays for the non-terminal paths. The usage merge and sendHandedFindings may run first as today. shedengine's step (internal/shedengine/run.go:416-434) persists a Halt Stuck with a nil error whatever the context's state, since the pause arm keys on a non-nil callErr. Unverified: whether a cancelled step's caller overwrites the blocked status with paused afterwards; read the cancellation handling in shedengine's Run loop before relying on it."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/recipes/darn-recipe.yaml:269
    summary: The Code-Burler-Fix verify-gate comment in the darn, sampler and arras recipes still says the gate re-prompts the fixer until it passes, with no word of the terminal halt that keeps the round.
    fix: "In the Code-Burler-Fix row's verify-gate comment of contracts/recipes/darn-recipe.yaml (lines 269-275), add one sentence that a failure no fix mends, such as a cost baseline or a run no test judged, halts the run at this row and keeps the round for judgment on resume. The Darn-Write comment at line 153 is a model. Make the same edit in the matching BurlerFix comments of contracts/recipes/sampler-recipe.yaml and contracts/recipes/arras-recipe.yaml; their line numbers were not read."
---

## Review

The diff turns a terminal fix-row gate failure into a Halt that keeps the round. The control flow is right: shedengine blocks at the row, counts no bounce, and on resume `Call` finds the complete, unjudged round and hands it to the Bouncer. A goto to Code-Burler-Review reaches the same hand-on. Finalize's pre-verify gate still runs before anything lands, so a tree no test judged cannot land unchecked.

Against the board entry's Idea the change falls short in two required points (F1, F2), and the halt's text misleads the parent (F3, F4).

### [BLOCKING] The cost-baseline halt carries no counts

**Location:** `internal/loomshed/verifygate.go#verifyFailureFindings`, shown at `internal/shedadapters/burlerfix.go:480`

**Issue:** `BudgetStop()` appends `BudgetFindings`, which `gateslot.FindBudgetFindings` fills with package import paths alone (`budgetrecord.go:201-215`). The measured, baseline and allowed figures are only on the `gate test: budget finding:` log lines, and `terminalGateStop` drops them. The test's `budgetStop` constant invents `internal/landingshed: 2845 git calls over its cost baseline of 2194`, text the real producer never writes, so the test certifies a reason production cannot give. The change description claims the counts are carried.

### [BLOCKING] Halt ways forward still name a verb a batten run refuses

**Location:** `internal/shedadapters/burlerfix.go#wayForward`

**Issue:** The Idea's second sentence asks every halt's way forward to name the verb that serves the run's recipe. `wayForward()` is unchanged and still names `lym loom goto`. That includes the "round N has no accepted review" refusal the board entry quotes. The new halt names no resume verb. The summary defers this to a follow-up, but the decision record holds no decision that does.

### [MEDIUM] An unjudged stop's halt states two opposite resume effects

**Location:** `internal/shedadapters/burlerfix.go:480`

**Issue:** The verify gate's unjudged sentence says "resuming it runs the gate again". The appended clause says a resume hands the fix to judgment, which is what the code does. The parent cannot tell which happens, and the fix gate never re-checks the tree.

### [MEDIUM] The halt drops the log path its own text points to

**Location:** `internal/shedadapters/burlerfix.go#terminalGateStop`

**Issue:** The kept paragraph says each package's budget finding line "in the output" names what rose, but the `Full log:` paragraph is cut. The findings file is deleted with the run directory, so the halt leaves no route to the log.

### [MEDIUM] The no-work skip path spawns a fixer on a terminal stop

**Location:** `internal/burlerengine/fix.go#checkGates`

**Issue:** With a review holding no fixer work, `checkGates` ignores `Terminal` and Fix spawns a fixer over "No rerun or fixer mends it". The halt follows only once that session's gate fails again, a fix session the Idea says not to run.

### [MEDIUM] The kept round's fixer report skipped its own gate

**Location:** `internal/shedadapters/burlerfix.go:477`

**Issue:** The verify entry precedes the fixer-report entry, and a terminal result finalizes at once. The report may be missing or malformed, yet the halt keeps the round, and `roundComplete` passes it to the Bouncer on resume.

### [LOW] A late cancellation hides the terminal stop

**Location:** `internal/shedadapters/burlerfix.go:460`

**Issue:** `cancelErr` returns before the terminal branch, so the run pauses instead of blocking. Its resume hands the kept round to judgment with the stop unreported.

### [LOW] Recipe comments describe the old gate behaviour

**Location:** `contracts/recipes/darn-recipe.yaml:269`

**Issue:** The BurlerFix verify-gate comments still describe only re-prompts until pass, with nothing about the terminal halt that now keeps the round.

## Rejected

- code-affected-set F2, the halt sets no `HaltKind`: the field is optional and in the producer's own vocabulary (`shedengine/producer.go:85-88`). The kinds it compares against are landing kinds that `sheddriver/landingrerun.go` reads to auto-rerun a landing halt. Reusing one at the fix row would trigger a landing rerun the row does not want, and no reader needs a kind for this halt.
- code-affected-set F4, the test fixture does not match production: this is the same defect as F1, and F1's fix rebuilds the fixture.
- code-correctness F3 and code-scope finding 1, the missing counts: merged into F1.
- code-affected-set F1, the contradictory and unreachable way forward: split into F3 and F4, which match code-correctness F1 and F2.
