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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1, F3 and F6 share files, so they went in one commit, `b36074bca`.
  - F1: `confirmed` in `internal/gatecli/ratchet.go` keeps a CPU rise standing on a re-run elsewhere only when that machine holds no CPU baseline of the package.
    A machine that holds one is judged against it through the existing `secondRises` lookup.
    The `confirmed` doc and `budgetdoc.go` say so.
    `TestBudgetJudgment` renames the `kiln` row to name the no-baseline case and gains a row for a re-run on `septim`, which holds a baseline and comes in within it.
  - F3: `touchedDirs` in `internal/gatecli/budget.go` marks `touchedTests` for a path under a fixture directory of `langtable.ScopeGoPackages`, beside the test-file check.
    The Go row's `fixture_dirs: [testdata]` is what `FixtureDirsOf` returns (`internal/langtable/languages.yaml:12`).
    `touchedDirs`, `testsChangedOf` and the `budgetdoc.go` line name the fixture directories.
  - F6: `checkCosts` prints the within-notice for every rise of the overrun that neither the finding nor the loaded list holds, through the new `risesWithout`.
- F2: `pattern/PATTERN-test-speed.md` gains the loaded-host bullet under the cost-baseline section, commit `649e42891`.
- F4: the `package_cpu_factor` comment in `internal/gateslot/template.yaml` states the loaded-host exception, commit `76a7e4030`.
- F5: `_lym/landing/summary.md` states the loaded-host rule as a judgment with no claim about the archived logs.
  The same edit corrects the summary's other-machine, `tests changed:` and `IsAnyTestFile` lines for F1 and F3.
  `lym loom validate-description` answers `ok: true`.
  The file sits under `_lym`, so no commit holds it.
- F7: `riseDecimals` in `internal/gateslot/budgetrecord.go` also requires a non-whole baseline to read non-zero at the chosen decimals, and `TestRisesText` gains the 0.03 baseline row, commit `5e82447c9`.
- Self-check follow-up to F3, commit `86fd4e4ad`: the stop wording in `internal/verifytree/verify.go` (`BudgetStop`) now says "test or fixture file", with the doc comments of `verifytree`, `gateslot` and `gatecli/run.go` that name the edited files.
  No test asserts those words.

Red-checks:

- `TestBudgetJudgment`, row "a CPU rise passes when the re-run lands on another machine whose own baseline it comes in within": with `!onRerunHost` dropped from the `confirmed` condition, the gate ran it and it failed (a CPU cost finding appeared, exit 1 where 0 was wanted).
  The code was restored and `git diff` came back empty.
- `TestRisesText`, row "a small fractional baseline keeps the decimals that stop it reading as zero": with the baseline term dropped from `riseDecimals`, the gate ran it and it failed (`a baseline of 0.0 allows`).
  The code was restored and `git diff` came back empty.
- F3 and F6 added no test: a `touchedDirs` test needs a git-backed fixture, and the cleared-rise notice reaches stderr and the log only, so neither is a coverage gap the test-economy rule admits.

Gate: `lym gate test --guards` over `./internal/gatecli`, `./internal/gateslot` and `./internal/verifytree` passed after the last change, vet and the tier0 and tier1 guard steps included.
`lym loom lint-comments` against the merge base with `main` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: the stop wording and sibling comments still said "test files" after F3 widened the clause.
  Disposition: fixed (commit `86fd4e4ad`).
- fix-code-consistency, LOW: the `touchedTests` comment at `internal/gatecli/run.go:613` still said "a test file".
  Disposition: fixed, in the same commit.
- fix-code-consistency, unchecked set: F5's set, other statements of the archived-logs claim, was not searched beyond the summary.
  I searched `_lym/landing` and the repository's non-record files for it and found no other statement. No change.

The lens reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.
No fork created a throwaway repository, and `.scratch` holds none.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
