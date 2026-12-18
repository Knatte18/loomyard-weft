## Goal

````markdown
Imported from [issue #505](https://github.com/Knatte18/loomyard/issues/505).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `.lym/verify/verify-15.log`.

## What happened

The `loom-halt` note flattens the stop report into one run-on line.
The report's newlines are gone, so the "Log tail" and the gate's own `gate test:` lines run together and cut off mid-word with `...`.

Quoted from a halt note (Code-Bouncer, `bounce-budget-exhausted`):

```
...Full log: .lym/verify/verify-15.log Log tail: om/Knatte18/loomyard/internal/testkit/envkit	3.950s --- PASS: TestEnforcement_FabricVocabulary/tree-scan (3.97s) --- PASS: TestEnforcement_FabricVocabulary (3.97s) === RUN   TestEnforcement_LocationLiterals ...
gate test: budget finding: tier1 .../farmlive took 81.4s on septim and 64.1s on neve in its re-run, over its budget of 60s, the default; slowest tests: TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn 64.1s, TestAReleaseOfTheServersMachineInstallsOnTheMachi... gate test: the change touches PATTERN.md, cmd/lym/daemonwakeups_test.go, ...
```

The tail also begins mid-path (`om/Knatte18/...`), so the cut is made on bytes and not on a line.

## Why it is abnormal

A halt note is what the operator, the driver and the reflection pass read to learn why a run stopped.
With the lines joined, the one finding that matters (the budget finding line) is buried among passing-test output and cut inside a test name.
The way forward the report itself names, "each package's budget finding line in the output names what rose", cannot be followed from the note.

## What to do

Keep the stop report's line structure when the halt note is written, and cut a log tail at a line boundary.
Put the failure lines (budget findings, failed runs) ahead of the passing-test tail.

Provenance: halt-note-flattens-stop-report/loom-halt.md, peer-service-pairing/loom-halt.md, triage-line-undelivered/loom-halt.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-door-should-be-one-way (class consistency, severity MEDIUM, open in rounds 1)
  - reroute-cap-halt-flattens-report (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
