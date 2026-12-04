---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/landingshed/verifygate.go#repeatsFailure
    summary: any probe failure with a positive exit counts as a repeat, so a probe that fails because a probed package does not exist on an earlier prefix blames an innocent run in the bisection
    fix: "Count a repeat only when the probe's own failure report names at least one of the probed tests. In internal/landingshed/verifygate.go, have failedTestsProbe return the probe's targets beside its call (the []gateslot.FailedTest that gateslot.RerunTargets gave failedTestsRun; return them from failedTestsRun as well). Pass those targets through bisectBatch and gateChainCommit to repeatsFailure. In repeatsFailure, after the current status checks, read result.Log, run gateslot.RerunTargets on it, and set repeated only when it reports ok and at least one returned target is in the probed set (gateslot.FailedTest is a comparable struct, so slices.Contains works). Any other failed probe returns false, so the prefix runs its whole gate. Update the doc comments of repeatsFailure and gateChainCommit to say a repeat is a failure report naming a probed test. Add a TestVerifyGate_RepeatsFailure row whose probe fails with a log naming no probed test (a build failure report) and wants false. Unverified: the exact failure report `lym gate test` writes when `go test` cannot find a named package; the fix holds whatever that shape is, since only a report naming a probed test counts."
    origin: lens:code-correctness
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_BisectsAFailedBatch
    summary: no test drives the bisection with a non-empty probe, so a break that takes a passing probe as the prefix's pass, and lands unverified code, or ignores a repeated failure goes uncaught
    fix: "Add one subtest to TestFinalizeQueue_BisectsAFailedBatch whose gate, on a tree holding fail.txt, prints a failure report naming a Go test (gateslot.FailureReportHeader, a `tier0 (exit 1), log ...:` line, a `  example.com/m/a TestA:` line, an output line and gateslot.FailedRunsPrefix) and exits 1, and which records each command it runs. Assert that a prefix holding fail.txt runs the probe call and no whole gate, that a prefix without it runs the probe and then the whole gate, and that only the prefix that passed the whole gate lands. Unverified: that the fixture's headGate lets a probe call (a `lym gate test ... -- -run` command) be told apart from the whole gate call in its recording; if it does not, record the command text the gate is invoked with."
    origin: lens:code-tests
  - id: F3
    severity: LOW
    class: design
    location: internal/landingshed/verifygate.go#failedTestsProbe
    summary: a probe that runs a leaked-process package whole carries no ` -- `, so its recorded pass on a prefix tree counts in passedByAnotherCall as another call's whole pass and can narrow the leader's later own gate on the same tree
    fix: In failedTestsProbe, return "" when any target gateslot.RerunTargets names has an empty Test, so the bisection probes only named tests and a package run whole is never probed. To keep that shape, have failedTestsRun return the targets beside the call (as F1's fix already needs) and test them in failedTestsProbe. Add a TestFailedTestsProbe_RunsOnlyNamedGoTests row with a log whose only failure is a package left running outside any test, as the TestVerifyGate_RerunsATestFailureOnce leak row builds it, and want "". Update the doc comment to say the probe runs named tests only.
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: consistency
    location: internal/landingshed/doc.go:136
    summary: the new clause that the whole verify never runs twice on one head contradicts the gate-config-refused rerun of the whole call that the same package doc states at line 127 and checkResult performs
    fix: "In internal/landingshed/doc.go, replace `the whole verify never runs twice on one head.` with `a test failure never runs the whole verify twice on one head.`. In the rerunTestFailure doc comment in internal/landingshed/verifygate.go, replace `the whole verify never runs again on the same head.` with `a test failure never runs the whole verify again on the same head.`."
    origin: lens:code-affected-set
  - id: F5
    severity: LOW
    class: consistency
    location: pattern/PATTERN-gate-slot.md:138
    summary: the gate-slot background still says every Finalize failure whose report lists tier and guard runs alone reruns once on the same head, but a failure whose tests cannot run alone, such as one that is not Go, now takes no rerun
    fix: "In pattern/PATTERN-gate-slot.md, after the line `and a passing rerun is recorded as flaky.`, add the line `A failure whose tests cannot run alone, such as one naming a test that is not Go, takes no rerun.`"
    origin: lens:code-affected-set
  - id: F6
    severity: LOW
    class: design
    location: internal/landingshed/verifygate_test.go#TestFailedTestsProbe_RunsOnlyNamedGoTests
    summary: the GoTestFailure, TestThatIsNotGo and BuildFailure rows re-pin the log parsing TestVerifyGate_RerunsATestFailureOnce already pins, and the GoTestFailure row's expected call is computed with gateslot.FailedTestsCall, the function the code under test calls
    fix: "Drop the TestThatIsNotGo and BuildFailure rows, whose cases TestVerifyGate_RerunsATestFailureOnce covers in its rows `a failure naming no Go test is not rerun` and `a build failure is not rerun`. Keep the GoTestFailure row and assert the literal call `lym gate test --wait --stop-on-fail --tier 0 example.com/m/a -- -run '^(TestA)$'` instead of the goRerun built by gateslot.FailedTestsCall, as TestVerifyGate_RepeatsFailure does. Keep the NoLog and UnreadableLog rows. Unverified: that the literal matches FailedTestsCall's output on every GOOS the tier0 suite runs on; TestVerifyGate_RepeatsFailure uses that literal only as an opaque probe string, so it does not establish this."
    origin: lens:code-tests
---

### [BLOCKING] A failed probe counts as a repeat whatever caused it

**Location:** `internal/landingshed/verifygate.go#repeatsFailure`, used at `internal/landingshed/finalize_batch.go:459-471`

**Issue:** `repeatsFailure` reads any failed probe with a positive exit code as a repeat of the chain's failure.
Take a culprit run that adds a new package with a failing test.
On an earlier prefix that package does not exist, so the probe's `go test` of it fails with a setup error.
`tierTestTargets` falls back to running every target when it cannot list the packages (`internal/gatecli/tierrun.go:917-921`).
The prefix is then recorded as failing (`finalize_batch.go:341-342`).
The bisection blames an innocent earlier run, sets `OutcomeFailed` on it, and leaves out every run after it.
When that run is the leader, `failAsCulprit` sends it to its fixer with the probe's log (`finalize_batch.go:359-361`), and a fixer attempt is spent on a failure its tree does not have.
The decision record asks for a probe whose repeat failure marks the prefix failing.
A failure unrelated to the probed tests is no repeat.

### [MEDIUM] The bisection probe has no flow test

**Location:** `internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_BisectsAFailedBatch`

**Issue:** The batch gates in `TestFinalizeQueue_BisectsAFailedBatch` print a tier summary but no failure report naming a Go test.
So `failedTestsProbe` returns "" in every subtest, and the probe branch of `gateChainCommit` (`finalize_batch.go:459-472`) never runs under test.
`TestVerifyGate_RepeatsFailure` pins only how a probe's result is classified.
Nothing pins that a passing probe still runs the whole gate before a prefix may land, which guards against landing unverified code.
Nothing pins either that a repeat skips the whole gate.

### [LOW] A whole-package probe pass can narrow a later gate on the same tree

**Location:** `internal/landingshed/verifygate.go#failedTestsProbe`

**Issue:** When the chain's only failure is a package left running outside any test, the probe runs that package whole.
`gateslot.FailedTestsCall` renders that as a tier call with no ` -- ` (`internal/gateslot/tiers.go:624-629`).
A passing probe on a prefix records that command's pass on the prefix's tree.
`passedByAnotherCall` (`verifygate.go:228-246`) counts any recorded command without ` -- `, `--card` or the red-first prefix as another call's pass.
Prefix 1 is the leader's own work on the base, and its tree can equal the tree the leader gates alone later.
The one-package probe could then let the leader's own gate narrow itself.
The same-head rerun had this exposure before the diff; the probe adds a new way to reach it.

### [LOW] The package doc says the whole verify never runs twice on one head

**Location:** `internal/landingshed/doc.go:136`

**Issue:** The new clause contradicts `doc.go:127`, which states the gate-config-refused rerun.
`checkResult` performs that rerun of the whole call on the same head (`verifygate.go:382-386`).
The same over-broad clause stands in the `rerunTestFailure` doc comment (`verifygate.go:408-409`).

### [LOW] The gate-slot background describes the old rerun

**Location:** `pattern/PATTERN-gate-slot.md:138`

**Issue:** The background says a Finalize gate failure whose report lists tier and guard runs alone reruns once on the same head.
After the diff, such a failure whose tests cannot run alone gets no rerun (`verifygate.go:426-430`).
The diff updates `PATTERN-landing.md` and the package doc but leaves this rule document stale.

### [LOW] The probe test re-pins covered parsing and computes its expected call

**Location:** `internal/landingshed/verifygate_test.go#TestFailedTestsProbe_RunsOnlyNamedGoTests`

**Issue:** Three of the test's rows repeat what `TestVerifyGate_RerunsATestFailureOnce` already pins about which logs give a run of failed tests alone.
Only the NoLog and UnreadableLog rows reach code of `failedTestsProbe`'s own.
The GoTestFailure row's expected value comes from `gateslot.FailedTestsCall`, which `failedTestsRun` calls, so that row passes by construction.

## Rejected

- The `Loosened-Check:` trailer's cause is no measurement: not kept. The dropped `wantDropped` assertion and the whole-call rerun rows pinned behaviour the decision record removes ("The same-head rerun drops its whole-verify fallback"). The rows that still apply were moved to the Go failure with every assertion kept, so no check of surviving behaviour was loosened.
- Scope: no finding. Every change traces to the added entry "Bisection probes each prefix with the chain's failed tests first", or is forced by a change that does. The diff leaves `internal/gateslot/template.yaml` and `cmd/lym` untouched, as the tiers-lint entries ask.
- Change description and merge danger: the summary's claims match the diff. `two-way` holds, since no record format, config meaning or outward push changes, and `landing` covers what the diff can break.
