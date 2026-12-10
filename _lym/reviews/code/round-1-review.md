---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:9
    summary: The study's new acted-on outcome names what was done but no landing commit or slug, which the index's definition of the outcome field requires and PATTERN-research-preamble binds.
    fix: "In the preamble's `outcome` of docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md (lines 9-10) and in the matching `Outcome:` line of its entry in docs/research/README.md (line 473), add the run's slug to the item, so it reads `(ranks 1 and 4, `ts-gatecli-task-gate`)`, the slug this run's records under _lym hold. Keep both texts identical apart from the README's indentation, and keep the rest of each line."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/test_integration_test.go:1095
    summary: The timeout row's unit drops from 3 s to 1 s, so a held stand-in that takes over 1 s on a loaded machine to start and record itself is killed first, and g.standIn fails the row after its 30 s wait.
    fix: "At internal/gatecli/test_integration_test.go:1094-1095, restore the unit to `helperUnitEnv + \"=3s\"` and the comment to `// The unit leaves the stand-in time to start and record itself under a loaded machine before the timeout kills it.` PATTERN-test-speed forbids a bound a loaded machine can reach, and that rule outranks the goal's request to shorten this timeout. In _lym/landing/summary.md, drop the \"The tier timeout row takes a 1 s unit, not 3 s\" bullet and the timeout-row line under Measurements. Add a Design decisions bullet saying the 3 s unit stays because the stand-in must start and record itself before the timeout. Leave the pre-existing 1 s row at internal/gatecli/scopes_integration_test.go:908 untouched; it is outside this diff."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md#Measurements
    summary: "The goal's aim, gatecli's task-gate tier1 under its 20 s target, is not shown met: the after calls measured 23.8 s alone and 26.6 s beside a tier2 run at a load of 28 to 31, and the computed join cap saved nothing measurable."
    fix: "Defer to the run's parent, who chooses one of two things. Accept: ranks 1 and 4 are built, and the after figures at a load near 30 stand, as the change description reports them. Or ask for more work: two more after calls on this branch's tree at a lower load, with the same `lym gate test --gate darn-write --host local ./internal/gatecli` command and gate status read, or a further cut such as rank 6 as a new task. The fixer changes no code for this finding."
  - id: F4
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfront_integration_test.go:82
    summary: The joinMargin comment says the margin lets the runner read the renewed lease, but the step depends on the opposite case, that a runner without the join would have read the lapsed lease and ended.
    fix: "Replace the two comment lines above `const joinMargin` with: `// joinMargin is how long a joining call outlasts the lease of the call that started the run:` and `// several of the runner's lease reads, so a runner the join did not renew would have ended by the time the call ends.`"
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:163
    summary: The new bullet on gatecli's farm-rig tests sits under the heading "Slow whole-repository checks carry //lym:only", which the rig tests are not.
    fix: "Rename the heading at pattern/PATTERN-test-speed.md:163 to `## Slow checks carry `//lym:only``. No other file links to the heading; a grep of the repository's .md and .go files finds it only at that line."
---

### [BLOCKING] The acted-on outcome lacks its landing slug

**Location:** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:9`, and `docs/research/README.md:473`

**Issue:** `docs/research/README.md:30` defines `outcome` as "what was done because of the study, each item with its landing commit or slug", and `pattern/PATTERN-research-preamble.md` makes the index's field definitions binding ("The index defines each field").
Every other `acted-on` entry carries a commit or slug (README lines 45 to 73).
The new outcome names ranks 1 and 4 with neither.
The landing commit does not exist before landing, but the slug does, so the item can carry it now.
`cmd/lym/researchpreamble_test.go` checks only shape, so the gate passes this.

### [MEDIUM] The 1 s tier-timeout unit races the stand-in's start

**Location:** `internal/gatecli/test_integration_test.go:1095`

**Issue:** The row needs the held stand-in to exec and write its record before the tier's timeout kills it: `g.standIn(t)` reads that record, and the row's process-gone check uses its pids.
At 1 s, a loaded machine can kill the stand-in before it records, and the row then fails after `standIn`'s 30 s `eventually`.
The diff's own comment change drops "under a loaded machine", the condition the unit was sized for.
The report's call A01 shows a bare `exit 1` shell build overrunning 200 ms at a load of 16.6, and this machine runs at loads of 10.8 to 35.8.
The change description itself says a shorter unit lets the timeout kill the stand-in before it records.
This is the kind of race `pattern/PATTERN-test-speed.md:239` forbids.
It is not BLOCKING because the 3 s unit before the diff was the same kind of race, now with less margin, and both after-calls passed at a load near 30.
The goal's "keeping every row that must time out on a unit it reaches at once" does not license it either: the row must time out, but its precondition, the stand-in's record, must not be beaten by the timeout.

### [MEDIUM] The aim's 20 s target is not shown met

**Location:** `_lym/landing/summary.md#Measurements`

**Issue:** The goal's `## Aim` is to bring the task-gate tier1 time under 20 s.
The change description measures 23.8 s alone and 26.6 s beside another worktree's tier2 run, and says so itself.
It also reports that the join step went from 4.68 and 4.76 s to 4.86 and 5.14 s, so the computed join cap saved nothing measurable.
The measurement follows the goal's method: two calls a side, `--gate darn-write`, the package alone, the gate status read before each call.
The figures are honest; whether the aim counts as met at that load is the parent's call, not the fixer's.

### [NIT] The joinMargin comment states the wrong reason

**Location:** `internal/gatecli/detachfront_integration_test.go:82`

**Issue:** `requireLive` after the joining call discriminates only if a runner without the join would have read the lapsed first lease and ended within the margin.
The comment says the margin is there so the runner "has read the renewed lease", which is not what the step's check depends on.

### [NIT] The section heading no longer covers its bullets

**Location:** `pattern/PATTERN-test-speed.md:163`

**Issue:** The farm-rig tests of `internal/gatecli` are not whole-repository checks, yet their new bullet sits under "Slow whole-repository checks carry `//lym:only`".

## Rejected

- code-scope's LOW scope finding, that the diff shortens none of the goal's "1 s timeouts": the non-farm 1 s row at `scopes_integration_test.go:908` is kept, and the change description's Design decisions names it and gives its reason. The goal's own guard, a unit each timeout row reaches at once, supports that reason, and F2 shows the 1 s unit is already at the edge. The other 1 s timeout the report names sits in `TestFarmLeaseFlowsOnOneLiveFarm`, which the diff moves to landing. No change to the target follows from the finding.

## Notes on the focus directive

- Join cap: the cap still covers the first call's grace, since `first.Deadline` is written as the call's deadline plus its grace (`detachfront.go:865`). A 500 ms margin under load can only weaken the check (F4 covers the comment), never fail a correct join. A cap that comes out near zero or negative happens only when the first lease has already lapsed, and the step failed in that case before the change too.
- `joinGrace = "3s"` is not one of the waits the goal names. The change description gives why it stays.
- `TestRunBuild`: each row checks `BuildTimeoutLine` with its own unit, the 1 min unit slows no passing row, and a crash-rerun row reruns "in 0s" whatever the unit. The `Loosened-Check:` trailer names the test, the change and a measured cause, call A01 at a load of 16.6.
- Farm markers: exactly the four rig tests the report names carry `//lym:only parent-align finalize`, each in the comment group directly above its `func Test…` line, and no light farm test is marked.
- Measurement figures are in the change description. The study's `status: acted-on` fits the index's vocabulary, which other partly acted-on studies also use. F1 covers the outcome text.
