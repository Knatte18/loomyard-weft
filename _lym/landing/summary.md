# Let the parent's circling call override a live arbiter hold

A review segment that escalates to the parent may also go to the run's arbiter.
Until now, while the arbiter's attempt held the stop, `lym loom circling accept` and `continue` from any other caller were refused until the arbiter handed the stop on or its deadline passed.
A parent that already had a settled answer, often committed on the branch by the fixer, then waited up to the arbiter's whole timeout.

The parent outranks the arbiter, so its call now passes over a live hold:

- `circlingVerb` runs every check it ran before (Bouncer row, settlement-table hold on accept, hard cap) and records the decision.
- Only after the record succeeds does it end the arbiter's attempt.
  It writes a new `overridden` mark into the attempt directory and stops the arbiter's strand through shuttle's stop verb.
  The envelope then carries `arbiter_attempt_ended` and the hub event names the ended attempt.
- If ending the attempt fails, the verb exits non-zero and says the decision stays recorded.
  The arbiter's attempt then ends at its deadline or at its own hand-on, after which `lym loom resume` applies the decision.
- The arbiter's own call is admitted only while its attempt holds the stop, as before.

On the arbiter-call side (`internal/shedarbiter`), an attempt carrying the overridden mark ends as a hand-on with the new cause `overridden`, whatever verdict the arbiter left.
Its question tells the parent to resume on its recorded decision, and it withdraws no circling decision: the budget-rule withdrawal does not apply, because the decision is the parent's own, not the arbiter's.
If the mark lands before the start records the arbiter's strand, the call stops that strand itself once the start returns.

## Design decisions

- Of the two remedies proposed, this takes the override by the parent, not an arbiter pre-check of whether the findings are already settled on the branch.
  The override is deterministic and does not depend on the arbiter reading the branch correctly.
- The decision is recorded before the attempt is ended.
  A record that fails, such as a decision the arbiter already recorded, leaves the arbiter's attempt untouched.
- The override still hands the stop on rather than resuming the run itself.
  That keeps the flow as it was: the parent records with `circling` and resumes with `lym loom resume`.
- The runner built for the strand stop comes from `pairShuttleRunner`, which was extracted from `stepStopRunner` so the circling pre-run can use it.

## Tests

- `TestCirclingVerb_Records` adds rows for a parent's accept and continue over a live hold.
  Each row asserts the decision is recorded and attempt 2 is ended.
  The two rows that asserted the old refusal are gone.
- `TestCirclingVerb_Refusals` adds a row where ending the attempt fails.
  It asserts the decision stays recorded and the refusal names the deadline and `lym loom resume`.
- `TestCall_Rerun` adds two rows.
  An overridden attempt whose arbiter left a resume verdict hands on with cause `overridden`.
  An overridden attempt whose stopped strand is gone hands on the same way.

## Merge danger

**Door:** two-way
**Blast radius:** loom
