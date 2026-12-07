---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#runSkippedHere
    summary: When the moved tests cannot run on this machine (no slots, a slot refusal, a refused build or a refused start), the tier still answers exit 0, so the call reads green while those tests ran nowhere
    fix: "In runSkippedHere's `cause != \"\"` branch, fail result for every cause, not only a build failure: append the line to result.causes and set result.record.Outcome to \"failed\" and result.record.ExitCode to e.buildExit when again.buildFailed, else 1. Keep result.toolSkips as the farm's, so report's toolSkipLine says the tests did not run. Change the doc comment's last sentence to say such a run fails the tier, and make the same change to the matching sentence in internal/gatecli/farmdoc.go (\"A line names every moved test, and a failure of theirs fails the tier\"), docs/gate-farm.md (\"and a failure of theirs fails the tier\") and the summary bullet in _lym/landing/summary.md that says the pass keeps its skips and is not carried."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: docs/gate-farm.md:253
    summary: The entry's first idea, that the farm sends uv and node to a Go hub's tiers without a hand install, is only documented; this hub's gate.farm.toolchains still lists only dotnet, so its tiers still find no uv or node on the farm
    fix: "Defer to the run's parent. gate.farm.toolchains is hub-wide config, which a task session may not write. Either the operator or hub orch applies `lym config gate --set farm.toolchains=[dotnet,python,typescript]` from the prime worktree and then runs `lym gate farm pair`, or the parent rules that the documented route is enough for this entry."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:9
    summary: The upkeep stencil excuses only a line naming tests skipped for a program not on the farm's PATH, but upkeep passes now also stand with capability skips named, in a line that reads "for a missing program or host capability"
    fix: "Change line 9 to read: A line naming tests skipped for a program or host capability the farm lacks is no failure of its own, whatever it advises:"
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute_integration_linux_test.go#fallbackCases
    summary: No test makes the moved tests fail on this machine, so nothing would catch a change that let the farm's pass stand over a local failure of a moved test
    fix: "Add a row to fallbackCases beside the uv row, with takesArgs set and the same farm (skipsUVOnTheFarm), whose piece echoes TestNeedsUV's run and fail events (needsUV(\"fail\")) with the package's fail line, and want records {\"failed\"} and a nonzero end code. Unverified: the rows' record loop and the fields runFallbackCase checks on end; read them before you add the row."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute_integration_linux_test.go#runFallbackCase
    summary: No test checks that a tier whose moved tests skip again here, or cannot run here, is not carried; the uv row never asserts end.toolSkipped
    fix: "Add a wantToolSkipped field to fallbackCase and assert end.toolSkipped against it in runFallbackCase. Add one row whose piece makes TestNeedsUV skip again for uv not on PATH, and want wantToolSkipped true. Once F1 is fixed, a row with noLocalSlots set wants a nonzero end code too. Unverified: that noLocalSlots reaches rerunOnLocalSlots's acquireSlot on this path; read how runFallbackCase applies it."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#skippedTestsRun
    summary: When the call's own {args} hold -args, the appended -run lands after it and goes to the test binary, which refuses -run, so the moved tests fail instead of running
    fix: "In skippedTestsRun, insert the selectTests words before the first word of run.args that is -args or --args (slices.Index), and append them only when there is none. The watch skip that tiers.go appends after request.args has the same flaw; leave it out of this change."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#runSkippedHere
    summary: When the local build for the moved tests fails, the line names no build log, unlike the budget re-run's line, and report does not call reportBlocked because result.buildFailed stays false
    fix: "In the again.buildFailed branch of runSkippedHere, add a cause that reads like budgetRerun's: fmt.Sprintf(\"gate test: the tests %s skipped on the farm did not run, since the build failed; see %s\", label, e.buildFailure)."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#runSkippedHere
    summary: The merged record keeps the farm's Discovered, Passed, Skipped, Launches and WallSec counts, so a moved test that passed here still shows as skipped in the summary line and run record, and the local launches are missing
    fix: "In runSkippedHere's success path, move each moved test that ran here from Skipped to Passed or Failed using again.record's counts (result.record.Skipped -= again.record.Passed + again.record.Failed; result.record.Passed += again.record.Passed), and append again.record.Launches to result.record.Launches. Unverified: the RunRecord field names for the counts and launches; read gateslot.RunRecord first."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:265
    summary: The upkeep paragraph says only a test that skips on the farm for a program not on its PATH stays skipped there, but a capability skip on an upkeep call also stands, named
    fix: "Change \"for a program not on its PATH\" at docs/gate-farm.md:265 to \"for a program or host capability the farm lacks\"."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecore/green.go:107
    summary: The PassFacts.ToolSkipped doc still says the test skipped for a program its host lacks, while its writer now also sets it for a missing host capability
    fix: "Change the comment to: ToolSkipped is set when a test of the run skipped for a program or host capability its host lacks."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/counters_test.go:168
    summary: The wantToolSkips field comment still says the tests that skipped for a program not on the PATH, while the changed row expects capability skips too
    fix: "Change the comment to: wantToolSkips is the tests that skipped for a missing program or host capability."
---

### [BLOCKING] A moved test that cannot run here leaves the tier green

**Location:** `internal/gatecli/farmroute.go#runSkippedHere`
**Issue:** `rerunOnLocalSlots` returns `tierResult{}` with a cause when it gets no slots, its build is refused, or the attempt is refused to start.
`runSkippedHere` changes the exit code only when `again.buildFailed` is set, so the tier reports exit 0 and only its carry is withheld.
The whole-tier rerun this replaces, `rerunAfterFarm`, halted the call with acquireSlot's nonzero code when no slots came.
So this path brings back the problem issue #420 reports: a gate that left a test unrun answers the same green as one that ran it.

### [MEDIUM] The farm still sends uv and node to a Go hub only by hub config

**Location:** `docs/gate-farm.md:253`
**Issue:** The diff documents that listing `python` and `typescript` in `gate.farm.toolchains` sends `uv` and `node`, which matches the farm blocks in `internal/langtable/languages.yaml`.
No code or config change makes this hub send them, and the change description says the key change is outside the diff.
The entry asks that a Go hub's tier find them on septim without a hand install.
The setting is hub-wide config, so the choice goes to the run's parent.

### [MEDIUM] Upkeep stencil names only program skips

**Location:** `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:9`
**Issue:** A capability skip such as `TestArea`'s now stands on an upkeep farm pass with a line naming it.
The stencil excuses only skips "for a program not on the farm's PATH", so an upkeep agent may treat the new line as a failure.

### [MEDIUM] No test fails a moved test here

**Location:** `internal/gatecli/farmroute_integration_linux_test.go#fallbackCases`
**Issue:** The new row covers only the case where the moved test passes on this machine.
Merging a local failure into the farm's pass is the critical half of the move, and no row tests it.

### [MEDIUM] No test checks that the pass is not carried

**Location:** `internal/gatecli/farmroute_integration_linux_test.go#runFallbackCase`
**Issue:** The runner never asserts `end.toolSkipped`.
A change that cleared the farm's skips on the no-run or skip-again path would let a later call carry a green that never ran those tests.

### [LOW] `-run` after a caller's `-args`

**Location:** `internal/gatecli/farmroute.go#skippedTestsRun`
**Issue:** `go test` passes every word after `-args` to the test binary, which defines only `-test.run`.
So the binary refuses the selection, and the move fails the tier.

### [LOW] The build-failure line names no log

**Location:** `internal/gatecli/farmroute.go#runSkippedHere`
**Issue:** The cause reads "the build on this machine failed" and names no `e.buildFailure` log, unlike the budget re-run's line.

### [LOW] The record keeps the farm's counts

**Location:** `internal/gatecli/farmroute.go#runSkippedHere`
**Issue:** The tier's summary line and record still count a moved test that passed here as skipped, and they leave out the local launches.

### [LOW] The upkeep doc paragraph names only program skips

**Location:** `docs/gate-farm.md:265`
**Issue:** The new paragraph's "On any other call" sets it against this paragraph, which still names only skips for a missing program.

### [LOW] Stale `PassFacts.ToolSkipped` doc

**Location:** `internal/gatecore/green.go:107`
**Issue:** It still describes only program skips, while its writer, `runEnd.toolSkipped`, now covers capability skips too.

### [NIT] Stale test field comment

**Location:** `internal/gatecli/counters_test.go:168`
**Issue:** The `wantToolSkips` comment still describes only program skips.

## Rejected

- code-correctness finding 4: a caller's `-run TestA/sub1` overridden by `-run ^(TestA)$`. The local run is a superset, and any extra failure it finds is a real failure in a test the tier holds. The case is rare, and a full-path selection would cost more than it saves.
- code-scope finding 2: a go-json tier with no `{args}` or `{targets}` still reruns whole. Rerunning the whole tier is the only way such a tier can run the skipped tests. The fork's alternative, letting the pass stand uncarried, would answer green over unrun tests, which is the issue #420 failure the entry asks to remove.
