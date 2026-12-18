## Goal

```markdown
Imported from [issue #490](https://github.com/Knatte18/loomyard/issues/490).

## What happened

Two runs found breakage from their own earlier steps only during a code-review fix round, because no gate before it had run the tier that shows it.

Guards tier: the first `--guards` run failed on a test-only-code guard that the range had broken before the round,
since its first commit removed the last production callers of two exported functions.
The review did not raise it, and clearing it meant removing both and moving their tests before any finding could be committed.

tier2: the sandbox smoke flow had never passed as reviewed: the board upsert lacked a type label, and its pusher outlived the package.
Both surfaced only when one run of the subtest was asked for.
The round's gate calls run tier0 and guards, so neither the implementing step nor the review showed it.

## Why it is abnormal

A test that has never passed, or a guard the run broke, gets through implementation and review unseen.
The fix round then has to repair it before it can commit its findings.

## What to do

Have the implementing gates run the guards tier,
and run once every test a run adds or changes in whatever tier it belongs to, or report it as not run, so the review sees that.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): Guards in the implementing gates, unrun changed tests named and shown to the review

Decision: Build A, B and C in this task. A: mark the dead-code guard //lym:only darn-guards upkeep, so the guard pass after Darn-Write's verify and after Weave runs it once per implementation, and Finalize still skips it. B: a --gate key of scope own gets the card scope's edited-tier run and its unrun-changed-test lines, so darn-write and code-burler-fix run a changed tier1 test once and name each changed test of another tier they leave unrun, with the call that runs it. C: on a pass the verify gate writes those unrun lines to a file under the run's verify dir, and the Code-Review prompt and rubric tell the reviewer to read it and raise any changed test left unrun that the change description does not name as not run.

Rationale: The entry asks that every added or changed test runs once or is reported as not run 'so the review sees that'; the writer's finding 3 shows the review sees no passing call's stderr, so A and B alone leave the entry's goal unmet. C's reach into loomshed, the review prompt and the rubric is the narrow part of the goal, not a new scope.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-d602b1 -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run gates-skip-guards-and-new-tests: Keep the darn-guards marker and leave darn-guards out of internal/gateslot/template.yaml's default gates. The fixer adds, after the marker line in pattern/PATTERN-test-only-code.md, that every hub of this repository declares gate.gates.darn-guards, since a marker naming an undeclared key refuses the gate.
<!-- /lym:ruling arbiter-r1-d602b1 -->
