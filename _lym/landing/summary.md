# Catch broken guards and unrun changed tests before review

Two kinds of breakage got through implementation and review unseen, and only a review fix round found them:
a guard the change itself broke, and a changed test in a tier the implementing calls never run.
This change closes both paths.

## The dead-code guard runs once the implementation is done

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` was marked `//lym:only upkeep`, so no call a task made before review ran it.
It now names `darn-guards upkeep`.
The `darn-guards` pass runs after Darn-Write's verify gate passes and after Weave, ahead of Code-Review.
A function the change leaves with no production caller now fails there, and the pass's cold fixer gets it.
No card, batch or landing call runs the guard, so a card may still add a function that only a later card calls.
`PATTERN-test-only-code` and `PATTERN-test-speed` say so.

## A scope-own key runs or names every changed test

The `darn-write` and `code-burler-fix` keys run the changed packages alone, over the tiers they list.
A test the change added or edited in another tier never ran there, and nothing said so.
A `--gate` key of scope `own` now does what a `--card` scope already did:

- it runs tier1 over each changed package whose test files the change edits, when no listed tier is or covers tier1;
- it closes by naming each changed test of another tier that it leaves unrun, one line per tier and package, with the `lym gate test --tier <n> <package> -- -run '^(<names>)$'` call that runs it.

The changed packages come from the call's own derivation, and the changed files from the diff against the parent branch's merge base.

## The review sees those lines

The writer and the review never read a passing call's stderr.
On a pass, the verify gate of Darn-Write and of the fix rounds now keeps the unrun-test lines in `unrun-tests.txt` in the worktree's verify directory.
`gateslot.UnrunTestsPrefix` is the prefix both the call and the gate use for the line.
A pass that names none clears the record, a skipped arrival leaves it, and the guard pass never touches it.
The Code-Review rubric gains an `unrun_tests` marker, filled from that record when a review round renders it.
It also gains a dimension: a listed test that the change description does not name among what was not run is a finding, MEDIUM at most.

## Design decisions

- `NewVerifyGate` takes an explicit `recordsUnrun` flag rather than inferring the site from its other arguments.
  The guard pass shares the verify directory, and its marked-test calls name no unrun tests, so a pass there would wrongly clear the record.
- A scope-own call sets its scope's modules to the merged changed packages.
  Every listed tier runs its own derived share, so those modules reach only the edited tier and the unrun-test lines.
- The dead-code guard stays off the landing gate. Code that the guard pass's fixer leaves still lands and waits for the upkeep run, as before.

## Not run

- `internal/gatecli`'s `TestGateTest_ScopeFlows`, a tier1 test, gains a step for the scope-own behaviour.
- `internal/loomshed`'s `TestVerifyGate_Scenario`, a tier1 test, gains a step for the record.
- The `TestReadRubric` and `TestLoomRubrics` tables take the new marker.

This session ran none of these tests: it only built and vetted the touched packages under the tier0 and tier1 tags.

Bound: a Weave run's first review reads no record, since the card and batch calls write none.

## Merge danger

**Door:** two-way
**Blast radius:** gates
