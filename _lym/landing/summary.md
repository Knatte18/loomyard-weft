# Run the dead-code guard early and report changed tests left unrun

Closes #490.

A guard the change broke, or a test that never passed, used to surface only when a later fix round first ran the tier that shows it.
This change moves both checks earlier and shows the reviewer what was not run.

## What changes

- The dead-code guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` is marked `//lym:only darn-guards upkeep`.
  The `darn-guards` pass now runs it once, after the implementation is done,
  so a function the change leaves without a production caller fails before review.
  Per-card, per-batch and landing runs still skip it, so a function that only later work calls does not fail them.
  The `upkeep` run on `main` still runs it.
  Every hub of this repository declares `gate.gates.darn-guards`, because a marker naming an undeclared key refuses the run;
  `PATTERN-test-only-code` states that, and `PATTERN-test-speed` notes that the guard now names `darn-guards` beside `upkeep`.
- A `--gate` key of scope `own` (`darn-write`, `code-burler-fix`) now behaves like a `--card` scope on two points.
  It runs tier1 once over each changed package whose test files the change edits.
  It also names, on stderr, each changed test of another tier that the call leaves unrun, with the call that runs it.
  The change is read from the parent merge base, so this holds when the derivation narrowed, widened to whole or took explicit targets.
  Bound: a `--guards` call over explicit targets names none.
  A whole scope now keeps every watched guard test, since it reads no narrowing from the change.
  The named line's prefix moves to `gateslot.UnrunTestsPrefix`, with `gateslot.UnrunTestLines` to read such lines back.
- A passing verify call records its unrun-test lines in `unrun-tests.txt` in the verify directory
  (`verifytree.WriteUnrunTests` and `ReadUnrunTests`).
  Each pass replaces the record, a pass naming none removes it, and a skipped run or a guard pass leaves it as it is.
  `loomshed.NewVerifyGate` takes a new `recordsUnrun` argument, set for the plain verify gates and unset for the `darn-guards` pass.
- The code-review rubric gains a `{{.unrun_tests}}` marker, filled from that record, and a "Changed tests left unrun" criterion.
  A listed test that the change description does not name among what was not run is a finding, MEDIUM at most.
- `scope.go` moves the card-reading helpers (`cardPackages`, `readCards`, `cardMatches`) into `scopecards.go` unchanged.

## Design decisions

- The guard runs in a pass of its own, not in the per-card or landing runs, because those would fail a change whose new function only later work calls.
- The record sits in the verify directory because the reviewer sees no passing call's stderr, so the stderr lines alone would never reach it.
- A guard pass leaves the record alone, since it runs marked tests only and says nothing about the changed tests.

## To check by hand

- `lym gate test --gate darn-write` on a branch that edits a tier3 test file: it should name the test and the call that runs it.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
