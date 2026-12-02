---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:71
    summary: "D4 assigns the skip to `verifytree.Verify`, which never reruns or spawns a fixer; the reruns and fixers live in its callers, so a budget-only result still reaches Webster's end-gate whole rerun, Weaver's plan-level verify rerun and verify fixer, and the queue-batch Finalize's bisection and fixer, where it is re-measured outside D3 or handed to a cold fixer"
    fix: "Rewrite D4's verdict-class paragraph (decision-record.md lines 71-72) to state the mechanism instead of the one function. The gate prints its own budget line. `verifytree.Result` gains a budget-only flag, read from that line the way `RunnerCrash` and `MemoryPressure` are read by `runnerCrashDetail` and `memoryPressureDetail` in internal/verifytree/verify.go. Every caller that today branches on `Unjudged()` before a rerun, a bisection or a fixer branches on that flag the same way. Name the classes of site this covers rather than a closed list: whole-verify reruns (Webster's end gate, Weaver's plan-level verify), the landing flaky rerun, the queue-batch Finalize's chain gate and bisection, and the row verify's `Terminal`. Change D4's Bound (line 75) to say a budget-only result is never rerun, bisected or handed to a fixer at any site that reads `verifytree.Result`. Add Weaver's plan-level verify to the halting sites on line 74. Extend the D4 acceptance criterion (line 123) so the existing broad tests of Webster's verify gate and the queue-batch Finalize also show a budget-only result halting with no rerun, tier0."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:75
    summary: "A result holding a budget finding and a test failure takes the existing path, so the landing flaky rerun runs only the failed tests and on a pass returns a result without the budget finding, and a cold fixer gets the budget finding in its report, which D4's own rationale forbids"
    fix: "In D4's Bound (line 75), replace `a result that also holds a test failure takes the existing path` with a rule that keeps the budget finding out of both paths. A mixed result's rerun never clears its budget findings: the rerun's verdict keeps the first run's budget findings, so a flaky pass of the failed tests leaves a budget-only result that then halts per D4. A cold fixer handed a mixed result gets only the test failures, never the budget finding. Add a row for the mixed result to the D4 acceptance criterion (line 123): its rerun pass leaves the budget finding standing."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:83
    summary: "D5 rests on the `finalize` key running the whole tree with no test held back, but Finalize narrows that call with `--diff` or `--tier0-base`, which skips unmatched `//lym:watch` tests, so a narrowed call can report an exemption droppable from a short measurement, and D6 can seed a ceiling from such a record"
    fix: "In D5 (line 83), restrict the droppable notice to a `finalize` call that is neither `--diff` nor `--tier0-base` narrowed, and drop the claim that the key always runs the whole tree. Add `a narrowed finalize call` to D5's Bound (line 86). In D6 (line 92), have the orch pick each ceiling from un-narrowed Finalize records only. Add a row to the D2/D3/D5 tier0 acceptance criterion (line 121): an exempt package under the default in a narrowed `finalize` call reports none."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:50
    summary: "D3 defines the touched set as packages whose directory holds a changed file, then equates it with the set the gate's `diff` scope computes, which also holds every package whose build or tests reach a changed one, so a run would be charged for over-budget dependents it never touched"
    fix: "In D3 (line 50), delete `the set the gate's `diff` scope computes` and define the touched set alone: the packages whose directory, or a non-package subdirectory of it, holds a file that differs between the worktree and its merge base with the parent branch, with no dependents added and no green-ancestor base."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:55
    summary: "D3 says a failed re-run leaves the first measurement standing but not whether a test that fails in the budget re-run fails the gate call, and D4's finding then has no second time to report"
    fix: "In D3 (line 55), state the verdict of a budget re-run in which a test fails: the call fails on that test failure like any tier run's, its package gets no budget finding (per D2's rule for a failed package), and the result is no budget-only result, so it takes the existing path. In D4 (line 67), say a finding whose re-run was killed names one measured time and the kill."
  - id: F6
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:54
    summary: "D3 has the re-run's measurements join the tier run's one record, but `lym gate report` sums `ElapsedSeconds` over `RunRecord.Launches`, so appending the re-run's launches there would count a re-run package twice"
    fix: "In D3 (line 54), say the re-run's measurements are kept in a field of their own in the tier run's record, beside D4's finding, and never appended to `Launches`, so the report's per-package sums keep counting the first run alone."
  - id: F7
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:53
    summary: "D3 bounds the re-run to one per tier run and the tier's timeout, but the re-run itself can meet `retryTier`'s shortage, crash or memory-pressure rerun and the farm's local fallback, which the record leaves unaddressed"
    fix: "In D3 (line 53), state whether the budget re-run goes through the tier's existing environment rerun and farm fallback. Recommended: it does not; a re-run that ends on a shortage, a runner crash, a memory-pressure stop or a farm attempt with no verdict counts as killed and leaves the first measurement standing. Make D3's Bound (line 60) say so."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:101
    summary: "The `PATTERN-gate-slot` constraint says D3's re-run adds no slot holder inside the call's held slots, yet D3 routes the re-run farm or local like any tier run, and a local run after a farm first run takes local slots of its own"
    fix: "In D3 (line 53), say the budget re-run takes the route of the tier run it follows and holds that run's slots, and change the constraint (line 101) to `the re-run of D3 runs under the tier run's own slots or farm attempt and adds no other slot holder`."
  - id: F9
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:45
    summary: "D2's claim that a touched package is never cached since its test binary changed is unpinned and false for D3's own touched set on a `test_cache` tier, where a changed non-Go file no test opens leaves the result cached; the real pin is the gate's default `-count=1`"
    fix: "Replace D2's last sentence (line 45) with the pinned fact: a tier runs `go test` with `-count=1` unless its `gate.tiers.<tier>.test_cache` is true (`TestCacheOffFlag` in internal/gateslot/pool.go and the `test_cache` text in internal/gateslot/template.yaml); on a `test_cache` tier, a touched package whose change no test reads can answer from the cache and is then unmeasured, which lets through only a package whose test time did not change."
  - id: F10
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:94
    summary: "D6's bound assumes one rebuild, but another machine of the hub still on the older `lym` warns that `gate.package_budget_exempt` is unknown and names the reconcile that removes it from the shared hub layer"
    fix: "In D6's Bound (line 94), add that until every machine of the hub runs the new `lym`, an older one warns on the key and names `lym config reconcile --layer default --apply`, which the orch and the operator do not run for that key in that window; or have the orch seed after every owner machine has rebuilt."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:119
    summary: "The tier1 acceptance criterion's exempt package must stay under its ceiling in real wall time without the ceiling's margin stated, which risks the test comparing a measured time to a bound a loaded machine can reach, against `PATTERN-test-speed`"
    fix: "In the first acceptance criterion (line 119), state that the exempt fixture package's ceiling sits far above its run time, such as a package that runs in well under a second with a 600 s ceiling, and that the over-budget fixtures sleep well past 1 s, so load can only move a time further from the bound it is judged against."
  - id: F12
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:104
    summary: "The last Constraint restates D6's rationale about the older `lym` warning; the fact is stated twice"
    fix: "Move the pin `per internal/configengine/config.go` (`warnUnknownKeys`) into D6's Rationale (line 95) and delete the Constraint bullet on line 104."
---

The record is well researched on its config placement (D1), and run settings cannot reach the new keys: `PrepareRunSettings` runs the local-layer check, which refuses a `Guard` key.
The defects sit in how D4's verdict class reaches the sites that rerun or fix, and in D5's premise that Finalize's call is always whole.

### [BLOCKING] D4's skip rests on a function that neither reruns nor fixes

**Location:** `_lym/discussion/decision-record.md:71`

**Issue:** `verifytree.Verify` runs the command once and parses its log for a timeout, a runner crash or a memory-pressure stop (`internal/verifytree/verify.go:363-504`); it spawns no fixer and reruns nothing.
The reruns and fixers live in its callers.
Webster's end gate reruns the whole verify on any failure that is neither timed out nor unjudged and logs a pass as flaky (`internal/websterengine/verifygate.go:577-604`).
Weaver's plan-level verify does the same, then hands a repeat failure to its verify fixer (`internal/weaverengine/verify.go:161-190`).
The queue-batch Finalize halts only on `Unjudged()` and otherwise bisects the chain, re-gating prefixes and sending the caller's own failing run to its fixer (`internal/landingshed/finalize_batch.go:158-206`).
A budget-only result at any of these is re-measured by a fresh gate call, so it can pass as flaky, or it reaches a cold fixer.
Both are outcomes D4 exists to prevent, and its Bound claims every site skips them.

### [MEDIUM] A mixed result's rerun clears the budget finding and its fixer gets it

**Location:** `_lym/discussion/decision-record.md:75`

**Issue:** `rerunTestFailure` swaps the command for `FailedTestsCall` when the log names failed tests, and returns the rerun's pass (`internal/landingshed/verifygate.go:386-415`); the budget finding is gone.
When the rerun fails instead, the existing path hands the whole report, budget finding included, to a cold fixer, which D4's rationale rules out.

### [MEDIUM] D5's Finalize call is not always whole

**Location:** `_lym/discussion/decision-record.md:83`

**Issue:** Finalize narrows its `finalize` call with `--tier0-base` when the merge-in brought parent commits, and with `--diff` otherwise (`internal/landingshed/finalize.go:1344-1348`, the `gates` comment in `internal/gateslot/template.yaml`).
A narrowed gate skips a `//lym:watch` test no changed file matches (`pattern/PATTERN-test-speed.md`, "Narrow tests carry `//lym:watch`").
An exempt package then measures short and is reported droppable, and D6 can pick a ceiling from such a record that a later whole Finalize breaks.

### [MEDIUM] D3's touched set is equated with the diff scope, which holds dependents

**Location:** `_lym/discussion/decision-record.md:50`

**Issue:** The `diff` scope is "the packages the diff from the merge base changes and every package whose build or tests reach them" (`internal/gateslot/template.yaml`, `gates` comment).
Read as written, a run changing a widely imported package is re-run and failed for over-budget dependents it never touched, against D3's rationale of charging only the run that changed the package.

### [MEDIUM] A test failing in the budget re-run has no stated verdict

**Location:** `_lym/discussion/decision-record.md:55`

**Issue:** D3 settles the measurement of a failed re-run, not the call's verdict, and D2's rule that a failed package already fails the run does not cover a package whose first run passed.

### [LOW] The re-run's measurements would double-count in `lym gate report`

**Location:** `_lym/discussion/decision-record.md:54`

**Issue:** `runReport` sums `launch.ElapsedSeconds` over `RunRecord.Launches` (`internal/gatecli/report.go:189-192`), the one per-package field the record has.

### [LOW] D3's one-re-run bound ignores the existing reruns the re-run itself can meet

**Location:** `_lym/discussion/decision-record.md:53`

**Issue:** `retryTier` reruns an attempt that hits a shortage, a crash or memory pressure (`internal/gatecli/tierrun.go:546-600`), and a farm attempt with no verdict falls back to a local run (`internal/gatecli/farmroute.go:175`).

### [LOW] The slot constraint and D3's routing disagree

**Location:** `_lym/discussion/decision-record.md:101`

**Issue:** A local rerun after a farm attempt takes local slots of its own (`rerunWait` in `internal/gatecli/tierrun.go:78-80`), so "adds no slot holder" and "routed farm or local like any tier run" cannot both hold.

### [LOW] D2's never-cached claim is unpinned and false for non-Go changes

**Location:** `_lym/discussion/decision-record.md:45`

**Issue:** Tiers run with `TestCacheOffFlag` (`-count=1`, `internal/gateslot/pool.go:504`) unless `test_cache` is set; there, a touched package whose changed file no test opens answers from the cache.

### [LOW] D6's window assumes every machine rebuilt

**Location:** `_lym/discussion/decision-record.md:94`

**Issue:** `warnUnknownKeys` warns on the hub's default layer and names `lym config reconcile --layer default --apply` (`internal/configengine/config.go:335-365`); a machine still on the old `lym` gives that advice after the seed.

### [LOW] The tier1 criterion leaves the exempt package's margin unstated

**Location:** `_lym/discussion/decision-record.md:119`

**Issue:** `PATTERN-test-speed` bars a test from comparing a measured real time to a bound a loaded machine can reach, and the criterion needs the exempt package to stay under its ceiling.

### [NIT] The older-`lym` fact is stated twice

**Location:** `_lym/discussion/decision-record.md:104`

**Issue:** D6's Rationale and the last Constraint carry the same fact.

## Rejected

- Existing-paths finding 1's own framing, a missing queue-batch site: kept as part of F1, which fixes the mechanism rather than adding one site to a list, per the rubric's call-site rule.
- The duplicates of F1 from bound-breaker F1, walkthrough finding 2 and existing-paths finding 2, and of F3 from interactions F4, existing-paths finding 4, bound-breaker F2 and walkthrough findings 3 and 4, are merged into F1 and F3.
- Interactions F2, a mixed result's cold fixer, is merged into F2 with interactions F1.
