---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_batch.go:679
    summary: A passing probe stands for a prefix's whole gate, but the probe can hold only the lowest failing tier's tests, so a prefix that breaks a higher-tier test the chain's gate also failed lands unchecked.
    fix: "In `gateChainCommit`, take a passing or skipped probe as the prefix's pass only when the probe's tests hold every test the chain gate's first failure report named; otherwise keep running the whole gate after a passing probe, as before the diff. Today `bisectBatch` gets the rerun's result (`verifygate.go:395-408` returns `second`), and the rerun call from `gateslot.FailedTestsCall` stops at its first tier whose tests fail again (`internal/gateslot/tiers.go:656-658`, `:708`), so the probe built from it by `failedTestsProbe` misses the later tiers' failures. Carry the first report's tests to the bisection, for example by having `leadBatch`'s gate capture `first` in `rerunTestFailure` through a hook on `verifyGate` beside `onFlakyPass` (no such hook exists yet; unverified that it is the smallest seam), and compare against `probe.tests`. Make the comments true to the result: `doc.go:110-111`, `finalize_batch.go:508-509` and `:602-603`, and `verifygate.go:438-439`. Add a row to `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns` (or to the bisection flow test) where the chain failed in two tiers, the probe holds only the first tier's tests and passes, and the whole gate runs."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-landing.md:46
    summary: The PATTERN-landing background still says each bisection prefix runs its whole gate when the failed tests pass, which the diff no longer does, and no Pattern-Departure trailer explains it.
    fix: "Rewrite the Bisection bullet's second line in `pattern/PATTERN-landing.md` to the rule the code holds once F1 is fixed: each prefix first runs the chain's failed tests alone; a prefix where they fail again fails, and one where they pass passes without its whole gate when they cover every failure of the chain's gate, else it runs its whole gate."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/landingshed/finalize_batch.go:679
    summary: "A probe pass takes the chain tip tree's pass of every other test as the prefix tree's pass, so a prefix that breaks a test a later run in the chain mends now lands with no gate over its own tree; the board entry's Idea only skips a whole gate on a head where one already passed."
    fix: "Leave the code as it stands and defer this finding to the run's parent, which rules on one of two choices: accept the gap the change description names under Design decisions (a prefix's tree is never gated whole after a passing probe), or keep the whole gate on a prefix whose probe passed when the prefix is shorter than the chain, which gives up part of the saving."
---

The diff makes a bisection prefix pass on a passing probe of the chain's failed tests, without running its whole gate.
It traces to the board entry's Idea through the Seen case, and the scope lens found every goal point built and nothing unrequested.
Two defects block it, and one choice goes to the parent.

### [BLOCKING] A passing probe can cover only part of the chain's failures

**Location:** `internal/landingshed/finalize_batch.go:679`

**Issue:** The new branch rests on the claim, repeated in `doc.go:111`, `finalize_batch.go:509` and `:603`, that the chain's whole gate failed on the probed tests alone.
That holds only when the probe names every failure of the chain gate's first report.
`checkResult` runs `rerunTestFailure`, and when the rerun fails again it returns the rerun's result (`verifygate.go:395-408`).
The rerun call joins one `--stop-on-fail` call per tier with `&&` (`internal/gateslot/tiers.go:656-658`), so a tier whose tests fail again stops it before later tiers run.
`failedTestsProbe` then reads the rerun's log, which names only that tier's tests.
Take a chain that failed `TestA` in tier0 and `TestB` in tier2.
The probe holds `TestA` alone, and a prefix where `TestA` passes now lands without anything checking `TestB`, which the whole gate caught before the diff.
The `failedTestsProbe` doc's new sentence, a pass passes the prefix, is wrong in the same case.

### [BLOCKING] The landing background still states the old bisection rule

**Location:** `pattern/PATTERN-landing.md:46`

**Issue:** The Bisection bullet says each prefix runs its whole gate only when the failed tests pass.
The diff skips the whole gate on a passing probe, and neither updates the background nor carries a `Pattern-Departure:` trailer.

### [MEDIUM] A prefix's tree is no longer gated whole after a passing probe

**Location:** `internal/landingshed/finalize_batch.go:679`

**Issue:** The chain tip's gate passed every other test over the tip's tree, not over a prefix's tree, which lacks the later runs' work.
A prefix that breaks a test a later run mends now lands, and the parent's history holds a commit that fails its gate.
The change description accepts this risk under Design decisions.
The board entry's Idea licenses skipping a whole gate only on a head where a landing gate already passed, and no gate passed on a prefix.
Whether the saving is worth the gap is the parent's call, so the finding is a `decision`.

## Rejected

- Correctness lens, LOW on the `failedTestsProbe` doc at `verifygate.go:438-439`: the same defect as F1, whose fix covers that comment.
- Handler check, no row for a `skipped` probe in `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns`: the test-economy rule admits no finding for a missing row of a single branch that neither broke before nor guards more than the `passed` row already does.
- Handler check, the `Loosened-Check:` trailer on `bd416df`: the removed row `ProbePassesWholeFails` pinned a path the diff removes on purpose, and the reworked `ProbePasses` row asserts the whole gate is never called, so no surviving behaviour lost its check.
- Handler check, the change description's account of the Seen case, that the first rerun on the full chain failed again: a claim about the run's history, not about the diff, and the hub events hold no trace of the gate calls to check it against.
