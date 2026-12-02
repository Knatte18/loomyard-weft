---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: deferred
    reason: The finding says to add the farm budget case once F1 is settled, and F1 is a decision-class finding the parent holds. Choice (a) keeps the re-run on local slots, and choice (b) changes the farm protocol, so the case's setup and the host it asserts depend on the ruling. A parent ruling on F1, or a note that F10 goes ahead under either choice, closes it.
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

F1 is decision-class and held by the parent, so this report leaves it out.

## Changes

- F2: deleted `Config.PackageBudget` from `internal/gateslot/config.go`, its sentence from `internal/gateslot/doc.go` and its line from `_lym/landing/summary.md`. Commit `gateslot: fix F2`.
- F5, F13: `FailedTests` in `internal/gateslot/runlog.go` passes over a budget finding line.
  A block of finding lines alone no longer refuses at the next run header, and the closing check counts the named tests over the whole report.
  `BudgetWayForward` is now `budgetWayForward`.
  `TestWatchdogLine` gained a report holding a failed test and a finding line, which must give that test with ok true.
  The `FailedTests` doc comment names the rule.
  Red-checked: with the finding case replaced by an impossible one, `TestWatchdogLine` failed with `FailedTests(report with a failed test and a finding) = [], false`.
- F3, F4, F7, F9 (`internal/gatecli/budget.go`, `budget_test.go`, `doc.go`):
  - `budgetRerun` treats any non-zero re-run exit as the re-run's failure, and `rerunTime` voids with "it failed in the re-run".
  - A voided re-run folds its stray line into the causes and sets exit 1 when it was 0.
  - `owningPackageDir` returns a Go file's own directory when no testdata, underscore or dot part was cut.
  - `TestBudgetJudgment` gained a package-level failure row and a stopped re-run with a stray file row.
    It also passes each result through `report` into `budgetRuns` and asserts `othersStand` per row through a new `wantOthersStand` field.
  - Red-checked: with the F3 condition back at `len(Failures) > 0 || strayLine != ""`, the package-level row failed (`checkBudget() exit 1, budget-only true, 0 failures; want 1, false, 1`).
  - With the stray-line fold disabled, the stray row failed (`exit 1, budget-only true, 0 failures; want 1, false, 0`).
  - With `budgetOnly` dropped from `runEnd` in `report`, the budget-only rows failed (`budgetRuns.othersStand after report = true; want false`).
  - F9 has no test of its own; no existing test covers `owningPackageDir`, and the finding asked for none.
- F6, F12 (`internal/gatecli/budget_integration_test.go`): `TestGateTest_PackageBudget` asserts each of the touched, untouched and exempt packages has exactly one launch in `Launches`.
  It no longer asserts the re-run announcement, the notice line or the finding line.
  `linesWith` stays, since the record-line check uses it.
  Red-checked at tier1: with `budgetRerun` appending the re-run's launches to `Launches`, the test failed with `launches of example.com/scopes/slowtouched = 2`.
  The same run also failed the `budget findings: ...; other failures: none` check, because the `report` break above was still in place.
  The restored tree passed.
- F8 (`internal/gatecli/counters.go`): `observeBudget` holds top-level test passes in `pendingTests` per package, resets it on the package's start, folds it into `timing.tests` on an uncached closing pass and drops it on a cached close or a fail.
  No test added: the finding is not a coverage gap.
- F11 (`internal/gateslot/config_test.go`): `TestConfigSpec_SetNestedKeys` asserts both budget keys are `configengine.CategoryGuard`.
  Red-checked: with `PackageBudgetSecKey` set to `CategoryCrossPair`, the test failed with `Categories["package_budget_sec"] = cross-pair; want the guard category`.
- Self-check wording fixes in `internal/gatecli/budget.go`, `internal/gatecli/doc.go`, `internal/gateslot/runlog.go` and `_lym/landing/summary.md`: the re-run sentence now says a re-run that fails, or any re-run that leaves a stray file, fails the call.
  The summary's test list names the added rows.
  `lym loom validate-description` reports ok.

Every break was restored by editing the code back. `git status` was clean afterwards and the tier1 test passed on the restored tree.
The Loosened-Check trailers for the three dropped assertions are on the F6, F12 commit.
The change description under `_lym/landing/summary.md` is not committed, since it sits under `_lym`.

## Self-check

- fix-code-correctness, MEDIUM: the new re-run sentence claimed a stopped re-run fails the call; it does so only through a stray file. Fixed as proposed in the code comment, `doc.go` and the summary.
- fix-consistency, LOW: the `FailedTests` doc did not name the passed-over finding lines. Fixed.
- fix-consistency, LOW: the summary's test list was missing the added rows. Fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

F10, with the reason in the frontmatter.

## Rulings

None.
