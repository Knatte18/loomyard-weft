---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmbeside.go:181
    summary: "A newer farm run that held a test back with the gate's own -skip hides that test from the expected list, so the finalize-only farm tests the goal names start after the farm run again."
    fix: "Let a record decide only the tests its run could have run. (1) In internal/gateslot/runlog.go add a field beside FarmSkips, such as `HeldTests []string` with the tag `json:\"held_tests,omitempty\"`, documented as the top-level tests the gate's own -skip left out of the run. (2) In runFarm in internal/gatecli/farmroute.go, where result.record.FarmSkips is set, also set it from run.skip. (3) In expectedFarmSkips replace the decided set with a map from package to the test names still open: the newest record of a package opens its HeldTests, a skip of an older record is taken for that package only when its top-level name (the part before the first /) is open, and each older record that names the package narrows the open names to those it held too. A record without the field holds nothing. (4) Update the docstring of expectedFarmSkips, the sentence in farmdoc.go that says the tests are those of the newest passing run, and the expected-list bullets of _lym/landing/summary.md. Add no new top-level test function; a row of TestFallbacksOverAScriptedFarm can hold the case if the fixer wants one."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Check by hand
    summary: "The goal's Check asks for gate records of a call placed on the farm, with the start of the local part and its tests and binaries before and after, and the change gives only the before figure."
    fix: "Leave the code in place and defer to the run's parent, who chooses one of two. Accept the gap, with the by-hand check in the description standing as the way to close it after installation. Or have the after figures taken from `lym gate report` once this version is installed: skipped_rerun_start against start plus wall_seconds, and skipped_rerun_tests and skipped_rerun_binaries of a second landing gate on the same farm machine. The run cannot give them itself while the installed version lacks the change."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmskips.go:146
    summary: "Farm-skipped tests that never ran here are reported as skipped on this machine, so the way forward names the wrong machine to fix."
    fix: "Add a bool field such as `onFarm` to toolSkip in internal/gatecli/counters.go, meaning the skip is the farm's although the result's other tool skips are this machine's. Set it on each of the missed skips appended at farmskips.go:146 and farmskips.go:198. In report in internal/gatecli/run.go, print toolSkipLine once for the unmarked skips with result.toolSkipHost(), and once for the marked ones with record.Host, each only when it has skips. Keep both groups in toolSkips, since end.toolSkipped and farmSkipTally count them. Put the field on toolSkip and not on tierResult: tierrun.go is at 999 lines and the limit is 1000."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: internal/gatecli/farmskips.go:202
    summary: "After the catch-up run nothing checks that the missed tests ran, so a farm-skipped subtest whose name does not exist on this machine passes the tier without running."
    fix: "In runSkippedHere, once rerunOnLocalSlots gave a result with exit code 0, call missedSkips(missed, again). When it returns any, take the result of withLocalRun and fail it through failedWithLine with a line that names those tests with nameToolSkips, says they skipped on the farm and that no test of that name ran on this machine, and gives as way forward to run their top-level tests here with --host local. Print the line to e.request.stderr and set failedHere. A subtest beneath a parent that skipped here counts as ended in missedSkips, so it does not trip this. Say so in the docstring of runSkippedHere. No new test is needed: every existing row's local run reports the tests it was asked for."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmskips.go:260
    summary: "The merged counts are wrong when a call runs each test more than once, as with -- -count=3, because one outcome per test is kept while the farm's counts hold every run."
    fix: "Keep counts per test in place of one outcome. Make goJSONCounter.outcomes, counter.Outcomes and tierResult.outcomes a map[testKey]tierCounts that countTest adds to on run, pass, fail and skip. In countLocalOutcomes, for each test of the local run: add its counts when the farm did not run the test; when the local run failed it, or the farm only skipped it and the local run passed it, subtract the farm's counts of that test and add the local ones; otherwise leave the record as it is. In missedSkips a test has ended when its passed, failed or skipped count is above zero, and a parent skipped here when only its skipped count is. Remove testOutcome and its constants if nothing else uses them, and update the docstrings of Outcomes, the outcomes fields and countLocalOutcomes."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md#Design decisions
    summary: "The description says the local tests cannot change files while they are being read, but a budget re-run on the farm reads and sends the worktree again while the local run may still be going."
    fix: "Limit the claim to the first send: say that the local run starts after the worktree is sent for the farm run, and that a budget re-run on the farm sends it again, possibly while local tests run. Add the same bound as one sentence to the farm section of internal/gatecli/farmdoc.go, after the sentence that says those tests start once the worktree has been sent. Do not make the farm re-run wait for the local run instead: with a full slot pool here that wait would hold the farm lease, which the goal forbids."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmbeside.go:119
    summary: "With a full slot pool here, the status shows the tier waiting for a gate slot while the tier runs on the farm, because the local run's wait record carries the tier's own site label."
    fix: "Add a string field to testRequest in internal/gatecli/cli.go, such as `siteNote`, that tierSite in internal/gatecli/run.go appends to the label when it is set. Set it on the request copy in besideFarm to words such as `(tests the farm skips)`, so both the wait record and the slot holder say what waits. Leave the Tier field of the holder record as it is, since readers match on it."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Check by hand
    summary: "The description does not name TestTypingLag among what was not run, although the diff changes that test and no passing verify call ran it."
    fix: "In the Check by hand section, name TestTypingLag as not run, with the call that runs it: lym gate test --tier 2 ./docs/research/reed/typing-lag -- -run '^(TestTypingLag)$'. Say that only its marker and doc comment changed."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdoc.go:274
    summary: "Two lists of what a finalize call still runs on this machine name only the skipped tests of a passing farm run, though the expected ones now start before the farm run has an outcome."
    fix: "At internal/gatecli/farmdoc.go:274 and docs/gate-farm.md:780, name the tests the farm is expected to skip beside the skipped tests of a passing farm run."
  - id: F10
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/gateslot/farmskips.go:25
    summary: "SkippedRerun.End is written to the run record, but nothing reads it and the goal does not ask for it."
    fix: "Drop the End field and its half of the doc comment in internal/gateslot/farmskips.go, the End value set in withLocalRun in internal/gatecli/farmskips.go, the words on when the last run ended at internal/gatecli/farmdoc.go:401, and `and ended` at _lym/landing/summary.md:37."
---

The change does what the goal asks.
The expected tests start in local slots once the worktree is sent, a skipped subtest is selected alone, and a failure on either machine fails the tier.
I traced every exit of a farm attempt: pass, failure, fallback, refusal, cancel, no verdict, crash, and a rerun on a peer.
Each one stops the local run and waits for it, and the lease is released before that wait.

I ran no tests in this review; the findings rest on reading the code, the hub's gate config and `lym gate report`.

What I settled for the focus list:

- **Local execution copy:** safe under concurrent use. It has its own output buffers and no phase hook, and it shares only values it reads.
- **`-run` selection:** Go's matcher splits the pattern into alternatives and levels as `goTestSelection` expects. Only the go-json counter has a selection.
- **Subtests run alone:** in `TestPeerLinkFlows` the subtest I read builds its own fixture. In `TestStrandLifecycle_RealTmux` each subtest is a function of its own. The description says the one in `TestFarmWorktreeFlowsOnOneLiveFarm` passes alone.
- **`TestTypingLag`:** the `darn-write` key lists tiers 0, 1 and 5, so no gate key runs this tier 2 test, and "runs only by hand" is true.
- **The before figure:** `lym gate report` shows 154 tests in 6 binaries for most landing gates of 2026-12-23, as the description says.

### [MEDIUM] A run that held tests back hides them from the expected list

**Location:** `internal/gatecli/farmbeside.go:181`

**Issue:** `expectedFarmSkips` lets the newest record that launched a package decide that whole package.
A run of another gate key leaves the `//lym:only finalize` tests out with `-skip`, and `listsFarmSkips` checks only for `-run`, so that run still records a list.
Take a landing gate that records a skipped subtest of `TestPeerLinkFlows`, then a `darn-write` or `code-burler-fix` run of `internal/gatecli` on the same farm.
The next landing gate finds the package decided and starts that subtest only after the farm run.
`TestPeerLinkFlows` and `TestFarmWorktreeFlowsOnOneLiveFarm` both carry that marker, and the goal names both.
The result stays correct, but the wait this change removes comes back for them.

### [MEDIUM] The goal's check on a real farm call is not done

**Location:** `_lym/landing/summary.md`, "Check by hand"

**Issue:** The goal asks for gate records that show the overlap and the tests and binaries started before and after.
The description gives the before figure and says the effect is not measured, since that needs this version installed.
The scripted-farm test shows the overlap, but it is no record of a real call.

### [LOW] Skips of the farm are reported as this machine's

**Location:** `internal/gatecli/farmskips.go:146` and `:198`

**Issue:** `withLocalRun` marks the result's tool skips as this machine's.
When the local run then fails, or a second one cannot start, the missed farm skips are appended to the same list.
`report` prints that they skipped on this machine and says to give this machine the missing program, but the farm is the one that lacks it.

### [LOW] A missed test that does not exist here passes unrun

**Location:** `internal/gatecli/farmskips.go:202`

**Issue:** The goal says every test the farm skips runs here before the call passes.
`runSkippedHere` joins the catch-up run without checking that the selected tests ended.
If a subtest's name depends on the host, `-run '^TestX$/^name$'` runs only the parent, which passes, and the tally counts the skip as run.
Before this change the whole top-level test ran in that case.
I know of no such test in the repository today.

### [LOW] Counts are wrong when tests run more than once

**Location:** `internal/gatecli/farmskips.go:260`

**Issue:** `-count` is no filter flag, so a call with `-- -count=3` still moves tests here.
A test skipped three times on the farm and passed three times here gives two skipped and one passed.
A local test that fails once and then passes is kept as passed, so the tier fails with no failed test in its record.

### [LOW] The no-change-while-reading claim misses the budget re-run

**Location:** `_lym/landing/summary.md`, "Design decisions"

**Issue:** `rerunOnFarm` calls `runFarmAttempt` with the plain tree, which reads the commit, the changes and the files again.
Only the fallback to this machine waits for the local run.
A local test with a temporary file in the worktree can so change what that second send reads.

### [LOW] The status shows a wait for a tier that is running

**Location:** `internal/gatecli/farmbeside.go:119`

**Issue:** The local run takes its slots through `acquireSlot`, which writes a wait record with the tier's site label.
`gateWaiting` in `internal/loomcli/reviewstatus.go` then shows `lym gate test tier1 waiting for a gate slot` while tier 1 runs on the farm.
Before the change that wait came only after the farm part.

### [LOW] TestTypingLag is not named as unrun

**Location:** `_lym/landing/summary.md`, "Check by hand"

**Issue:** The diff changes the test, and the verify call named it as a changed test it did not run.
The description says only that the rest of the test suite was not run.

### [NIT] Two lists of local work leave out the expected tests

**Location:** `internal/gatecli/farmdoc.go:274` and `docs/gate-farm.md:780`

**Issue:** Both say a finalize call runs the skipped tests of a passing farm run here.
The expected tests now also start here beside a farm run that later fails.

### [NIT] SkippedRerun.End has no reader

**Location:** `internal/gateslot/farmskips.go:25`

**Issue:** The field is written to every such record.
The report and the goal's check use the start alone.

## Rejected

- **Severity MEDIUM for the skips reported on the wrong machine (lens code-correctness):** kept as LOW, since the tier has already failed with its true cause printed beside the line.
- **Making the farm's budget re-run wait for the local run (both lenses' first fix):** the wait would hold the farm lease while the slot pool here is full, so F6 corrects the claim instead.
- **The `two-way` door:** the record gains optional keys that older readers ignore, and a revert leaves nothing that needs undoing.
- **A missing `Root-Cause:` trailer:** the board entry asks for a faster gate and is labelled an enhancement, not a bug.
