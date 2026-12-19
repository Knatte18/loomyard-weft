---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "the proposed last case, a run in which no package printed a cost line, is too narrow, since checkCosts in internal/gatecli/ratchet.go also takes no cost from a package that failed or did not pass outside the test cache; the description says no package that passed outside the test cache printed a cost line"
  - id: F4
    disposition: fixed
---

## Changes

Commit `5b20572d4` (F1, F2):

- F1: `finishTierRun` judges the filter and cost words on `request.args`, and records no slowest tests for a guard step or a run that skips watched tests.
  The docs in `budget.go`, `runlog.go` and `countersdoc.go` say so.
- F1, the unverified fact: the `TestGateTest_PackageBudget` fixture can hold a `//lym:only` test under a `--gate` key.
  The test now calls a `--gate` key of scope `all` in place of `--tier 5`, and its `exempt` package holds a held test.
- F1, red check: run through `lym gate test --tier 1 ./internal/gatecli` before the code change, the test ran and failed, with `slowest_tests` empty for all of its packages.
  It passed after the change.
- F2: `finishTierRun` drops tool-skipped packages from a clone of the package times; `runlog.go` and `countersdoc.go` say so.
  No test covers this, and the change description says so.

Commit `e7e1c5a0c` (F4): the report's long help names the reused-pass exclusion.

Change description (F1, F3): it states the cases that keep no slowest tests and those that carry no `cpu_seconds`, and drops the comparison with the cost ratchet.
It passes `lym loom validate-description`.

Verification: `lym gate test --guards` passed over `internal/gatecli` and `internal/gateslot` for F1 and F2, and over `internal/gatecli` for F4.
For F4 the `cmd/lym` tests matching `CLITree|Long|Help` passed at tier 1.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM (the description's ratchet sentence is false): fixed differently, the sentence is removed.
- fix-code-consistency, LOW (the `cpu_seconds` list misses a run whose costed packages all failed): fixed.
- fix-proposal, MEDIUM (the same ratchet sentence, also false for a farm run's locally rerun tests): fixed differently, the sentence is removed.
- fix-proposal, LOW (the `cpu_seconds` list misses cached and all-failed runs): fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
