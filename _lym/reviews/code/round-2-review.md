---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "repeatsFailure now reads the probe's log through gateslot.RerunTargets and counts a repeat only when the report is all named tests and one of them is in probe.tests; a missing package or a build failure gives no named report, so the prefix runs its whole gate. TestVerifyGate_RepeatsFailure pins FailedOnANonProbedTest and FailedToBuild as false."
  - id: F2
    status: open
    answer: "The fixer deferred it as needing a decision; no rebuttal was given and no test drives gateChainCommit with a non-empty probe, so it is carried as F1 of this round."
  - id: F3
    status: resolved
    answer: "failedTestsProbe returns no probe when any target has an empty Test, so every probe call carries ` -- -run` and passedByAnotherCall never counts its pass; the LeakedProcessPackage row pins it."
  - id: F4
    status: resolved
    answer: "doc.go:136 and the rerunTestFailure doc comment now scope the clause to a test failure, which agrees with the gate-config-refused rerun of the whole call stated at doc.go:127 and done in checkResult."
  - id: F5
    status: resolved
    answer: "pattern/PATTERN-gate-slot.md:140 now states that a failure whose tests cannot run alone takes no rerun."
  - id: F6
    status: resolved
    answer: "The TestThatIsNotGo and BuildFailure rows are gone and the GoTestFailure row asserts a literal call; its per-OS quote character matches verifyrun.QuoteArg, which quotes every argument on both shells."
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_BisectsAFailedBatch
    summary: no test drives the bisection with a non-empty probe, so a break in gateChainCommit's probe branch (finalize_batch.go) that takes a passing probe as the prefix's pass, and lands code no whole gate checked, or ignores a repeated failure goes uncaught
    fix: "Two choices, since the code disproves the seam the round-1 fix assumed. gateChainCommit builds its gate with newBatchGate(fz.deps), which wires verifytree.Verify directly, and the probe call is the literal `lym gate test ...` that gateslot.FailedTestsCall renders, so neither Deps.VerifyCommand nor the integration fixture's headGate can make the probe pass or fail on cue, and no unit test in internal/landingshed reaches bisectBatch or gateChainCommit. Choice A, build the seam: give Finalize an in-package field the batch gate's verify comes from (newBatchGate copies it onto verifyGate.verify when set), then add one test in internal/landingshed/finalize_batch_test.go that drives bisectBatch over a three-commit chain with a fake verify keyed on the command and the checked-out commit, asserting that a prefix whose probe fails runs no whole gate call and that a prefix whose probe passes runs the whole gate call before it lands. Unverified: how much of Deps (Detach, TaskHead, merge-in base, leftovers cleanup) a unit test of bisectBatch must fake; I did not read finalize_batch_test.go's fixtures. Choice B, accept the gap: leave the code as it is and pin the probe at the repeatsFailure and failedTestsProbe level only; that needs a `No test seam` record from the run's parent, which this fix cannot make."
---

### [MEDIUM] The bisection's probe branch runs under no test

**Location:** internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_BisectsAFailedBatch, with the untested branch in `internal/landingshed/finalize_batch.go#gateChainCommit`

**Issue:** The integration test's failing gate prints only a tier summary line, never a failure report naming a Go test, so `failedTestsProbe` returns the zero probe and every prefix runs its whole gate as before the change.
The new branch in `gateChainCommit` decides whether a prefix lands without its whole gate, and nothing would catch a break there:
a probe pass taken as the prefix's pass lands code no whole gate checked.
`TestVerifyGate_RepeatsFailure` and `TestFailedTestsProbe_RunsOnlyNamedGoTests` pin the probe's inputs and classification but not how `gateChainCommit` acts on them.
The round-1 fixer deferred this because the probe call has no seam; the code bears that out, so the carry offers both ways forward.

## Focus notes

- Probe repeat rule (`repeatsFailure`): settled, not a defect.
  A probe failing for a reason unrelated to the probed tests yields no all-named report from `gateslot.RerunTargets`, or one naming no probed test, and reports false, so the prefix runs its whole gate.
  A probed test that does not exist on an earlier prefix matches nothing under `-run` and passes, which also leads to the whole gate.
- Whole-package probe and `passedByAnotherCall`: settled, not a defect.
  `failedTestsProbe` drops any target with an empty `Test`, so every per-tier call in the probe carries ` -- -run`, and `passedByAnotherCall` excludes any command holding ` -- `.
  The same-head rerun in `rerunTestFailure` can still run a leaked-process package whole with no ` -- `, but that predates this branch: the review base's rerun rendered the same `FailedTestsCall`.
- Flow test: not settled by any test; carried as F1 above.
- Rerun wording: `internal/landingshed/doc.go`, the `rerunTestFailure` doc comment and `pattern/PATTERN-gate-slot.md` now agree with `checkResult`.
  The gate-config-refused rerun of the whole call is not a test failure, so "a test failure never runs the whole verify twice on one head" holds beside it, and a failure whose tests cannot run alone takes no rerun in code and in all three texts.

## Rejected

- `pattern/PATTERN-landing.md:32` says each prefix runs its whole gate "only when they pass", while a prefix with no probe, or whose probe fails without naming a probed test, also runs it. The line is no changed hunk of this incremental round and the gap is not BLOCKING, so it is not raised.
- `_lym/landing/summary.md` says `TestFailedTestsProbe_RunsOnlyNamedGoTests` pins no probe for a non-Go test and a build failure, rows round 1's fixes dropped. Not BLOCKING and not a changed hunk this round, so it is not raised.
- `verifytree.RemovePass` lost its landingshed caller but keeps callers in `internal/websterengine` and `internal/weaverengine`, so it is not dead code.
