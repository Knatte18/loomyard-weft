---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: deferred
    reason: "The probe the bisection runs is the literal shell call `lym gate test --wait --stop-on-fail --tier 0 ... -- -run ...` that gateslot.FailedTestsCall renders, and verifytree.Verify runs it through the shell with no seam (Deps.VerifyCommand only replaces the whole-gate command). An integration subtest would run the real lym binary, so it cannot make the probe fail or pass on cue, and a PATH shim cannot be set in a test whose parent is parallel. Closing it needs a decision: add a seam to landingshed.Deps for the probe's command (or its verify), or accept that the probe flow is pinned only at repeatsFailure and gateChainCommit's unit level."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Proposed the literal call `... --tier 0 example.com/m/a -- -run '^(TestA)$'`; the real call quotes the package, so the test asserts `'example.com/m/a'`, with the quote character chosen by runtime.GOOS since the renderer quotes per OS. The rest was done as proposed."
---

# Round 1 fixer-report

## Changes

Four commits: `8cf2cd7d3` (F1, F3, F4, F6 in `internal/landingshed`), `1a4963d6c` (F5), `702fb627a` (self-check follow-ups to F4 and F6),
and a gate repair that breaks two comment lines of F1's doc comments, one over-long and one wrapped mid-sentence, at sentence and clause boundaries.

- **F1** — `repeatsFailure` counts a probe failure as a repeat only when its log's failure report names a probed test (`gateslot.RerunTargets` and `slices.Contains`).
  A failure with an unreadable log or naming no probed test, such as a build failure, returns false, so the prefix runs its whole gate.
  A `testsProbe` type (call plus tests) replaces the bare probe string and passes through `bisectBatch` and `gateChainCommit`; `failedTestsRun` also returns its targets.
  Doc comments of `repeatsFailure` and `gateChainCommit` say so.
  Test: `TestVerifyGate_RepeatsFailure` gained rows `FailedOnANonProbedTest` and `FailedToBuild`.
- **F3** — `failedTestsProbe` returns no probe when any target has an empty `Test`, so a package is never probed whole; its doc comment says named tests only.
  Test: `TestFailedTestsProbe_RunsOnlyNamedGoTests` row `LeakedProcessPackage`.
- **F4** — `doc.go` and the `rerunTestFailure` comment now say a test failure never runs the whole verify twice on one head.
  The self-check found the same claim in the `TestVerifyGate_RerunsATestFailureOnce` doc comment, which now says it too.
- **F5** — `pattern/PATTERN-gate-slot.md` states that a failure whose tests cannot run alone takes no rerun.
- **F6** — dropped the `TestThatIsNotGo` and `BuildFailure` rows, kept `NoLog` and `UnreadableLog`, and the `GoTestFailure` row asserts a literal call instead of `FailedTestsCall`'s output.

Red-checks, each through `lym gate test` on the one package with a `-run` filter, the report showing the tests ran:
- `TestVerifyGate_RepeatsFailure`: with `repeatsFailure` returning true after the status checks, rows `FailedOnANonProbedTest` and `FailedToBuild` failed with `repeated = true; want false`.
- `TestFailedTestsProbe_RunsOnlyNamedGoTests`: with the empty-`Test` guard removed from `failedTestsProbe`, row `LeakedProcessPackage` failed, the probe returning the whole-package call.
Both breaks were restored; `git diff` was empty and `go vet` passed before the next commit.
The package's whole tier0 run passed after the last commit.

## Self-check

- fix-code-correctness, LOW: the `GoTestFailure` literal depends on the host OS's quoting — fixed, the test picks the quote character by `runtime.GOOS` (not run on Windows).
- fix-consistency, LOW: the `TestVerifyGate_RerunsATestFailureOnce` doc comment held the stale "whole call never runs twice" — fixed.
- fix-proposal, MEDIUM: same quoting point as the correctness lens — fixed with that change.
- fix-proposal, LOW: F3's guard drops the probe for a named test that sits beside a leaked package — no change; the rubric excludes an improvement the review did not ask for, and the result is correct, since the whole gate runs.
- fix-proposal, LOW: a repeating probe hands the fixer only the probed tests' failures — no change; the fix leaves it as it was and it is not wrong.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

F2, with the reason in the frontmatter.

## Rulings

None.
