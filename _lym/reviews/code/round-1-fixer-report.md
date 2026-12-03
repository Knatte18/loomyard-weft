---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer-report, round 1

## Changes

Commits, in order:

- `gateslot: fix F1, F4`: `internal/gateslot/runlog.go` and `internal/gateslot/failedtests_test.go`.
- `landingshed: fix F2, F3`: `internal/landingshed` files.
- `landingshed: fix F2`: a follow-up from the self-check, see below.
- `landingshed: break wrapped comments`: the `doc.go` and `gateAndFix` doc lines F3 and F2 added were wrapped mid-sentence;
  each is now whole sentences, one per line, with no change in meaning.

**F1.**
`leakedOutsideAnyTest` now returns true only when a package-level line is a leak line and every other such line fails nothing.
`isNonFailingPackageLine` accepts go's `exit status N` line, the hidden-count line, tmuxkit's machine-finding line and its remove-run-directory note.
Each opening is a constant beside `leakedProcessOpen`.
A leak line after a race report, or any other line, gives false.
The `TierRunFailures` row's extra line is `    exit status 1`, and a row with a leak after `WARNING: DATA RACE` expects nothing.
The `TierRunFailures` doc line now says "only failure".
The reviewer's unverified fact, that a real leaked-package failure holds no further line, was read in the archived gate logs under `_bolt/.lym/log-archive`:
the failure report of `clone-reset-keeps-unpushed` verify-1 lists the package with the leak line alone.

**F2.**
`FixerAttempts.JudgedSpent` (`judged_spent,omitempty`) records `Spent` when `Judged` was set.
`letThrough` sets both.
`gateAndFix` and `failAsCulprit` set `repairedEarlier = rec.Judged != "" && rec.Spent == rec.JudgedSpent`.
`rebaseAfterParentMerge` leaves it alone.
The existing repaired-failure row seeds `JudgedSpent: 2`, and a new row seeds `Spent` 2 over `JudgedSpent` 1 and expects `still fails` with no earlier failure named.
Self-check addition: the fix-review rejection that resets `Spent` to 0 also resets `JudgedSpent` to 0, so a count from before the reset never equals the new one.
That path has no test of its own, since a wrong halt wording there loses no data and corrupts no record.

**F3.**
The clause now reads "on an earlier failure, which has since passed,".
The `repairedEarlier` field comment, the `causeAndWayForward` doc, the `gateAndFix` doc and `doc.go` match.
The expected substring of the repaired-failure row matches.

**F4.**
`TestRerunTargets` is folded into `TestFailedTests`.
Its case struct holds an optional `rerun *rerunWant`; a nil value expects `RerunTargets` to read what `FailedTests` does.
Rows added: the tier0 failed test with the tier1 leaked package (rerun differs), a leak beside `exit status 1` (rerun differs), a leak after a race report, a leak past the cut, and a leak under a vet run.
`TestRerunTargets` and its closing `FailedTests` assertion are deleted.

**Red-checks** (`lym gate test --tier 0`, report showed the tests ran and failed):

- `TestTierRunFailures` and `TestFailedTests`: with the `isNonFailingPackageLine` rejection disabled (`case false && ...`), the race-report rows failed, `TierRunFailures() = [...], true; want [], false` and `RerunTargets() = [...], true; want [], false`.
- `TestFinalize_GateAndFixer`: with `&& rec.Spent == rec.JudgedSpent` removed from `gateAndFix`, the new still-failing row failed.
- Each break was restored by an edit, and `git diff` was empty before the next step.

## Self-check

- fix-code-correctness, LOW, `Spent` reset at a fix-review rejection leaves a stale `JudgedSpent`: fixed with my own change, the reset at `finalize.go` (merged with the fix-consistency finding below).
- fix-consistency, LOW, same finding: fixed, see above.
- fix-code-correctness, LOW, the hidden-count line is accepted although a hidden line could be a race report: disputed, premise false.
  The leak line is printed last by `afterRun` (`internal/testkit/tmuxkit/tmuxkit.go:170-203`), and `observePackageOutcome` keeps the first lines and counts the rest (`internal/gatecli/counters.go:117-123`),
  so a visible leak line means every earlier line, a race report included, is shown, and only later lines are hidden.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

- The fix-code-correctness hidden-count finding above is a self-check finding and not a review finding.
  Ground: premise false. Evidence: `internal/testkit/tmuxkit/tmuxkit.go:170`, `internal/gatecli/counters.go:117`.

## Deferred

None.

## Rulings

None.
