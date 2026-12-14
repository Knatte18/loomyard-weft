## Goal

````markdown
Imported from [issue #460](https://github.com/Knatte18/loomyard/issues/460).

**What happened.** A run halted `failed` at `Dependency-Await` (anomaly `producer-hard-failure`), and two halt notes with separate traces about 20 seconds apart carry the same error:

```
loomshed: Dependency-Await: clear the plan-ahead mark: board: a held board lock deferred the push of the commit, and the board is still ahead of origin: run `lym board sync`, then re-run the verb
```

**Why it is abnormal.** A held board lock is contention that passes by itself, yet it ends the row as a hard failure that asks for a manual `lym board sync`.

**What to do.** Have the row wait for the lock or retry the deferred push itself, and class the outcome as transient if it still cannot push.

Provenance: tent-git-host-runs/loom-halt.md, tent-git-host-runs/loom-halt-2.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - ahead-setter-retry-wiring-unpinned (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
