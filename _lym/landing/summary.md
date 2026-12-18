# Resume a fix row blocked on its gate-failed round

Closes #496

A Burler fix row whose fixer finished with a failed gate archives the round's review, fixer report and acceptance record, then returns a counted Stuck so the Bouncer's next round reviews afresh.
When that Stuck spends the fix row's bounce budget, the run blocks at the fix row itself instead of routing to the Bouncer.
The resume the halt names then calls the fix row again over the round it had already archived, and the row refused it with `round 1 has no accepted review`.
The way forward that refusal names, a goto to the review row and a resume, reviews the round again, fails the same gate and spends the same budget, so the run reached the same refusal a second time.

The review row was never the cause: a review it hands on to the fix row always has its acceptance record.

## What changes

- `BurlerFixProducer`'s gate-failed exit marks the round as retired by its gate, in a new `gate_retired` key of the round's snapshot record.
- A fix row call that finds no accepted review for its round, but finds that mark, hands on with a BudgetExempt Stuck and an empty path.
  That is the routing the blocked Stuck would have taken, so the Bouncer sends the run to a fresh review.
  The gate failure was already counted by the budget-capped entry, so the hand-on is not counted again.
- The next fix over the round clears the mark when it starts.
  A round retired for any other reason, such as a review that changed after it was accepted, is still refused with the goto way forward.

## Design decisions

- The mark lives in the fix row's own snapshot record, not in the run engine.
  A blocked budget halt re-calls its own row on resume for every recipe.
  Making that resume route onward instead would change every row's budget halt, while this failure is specific to a row that retires its own input before the budget check.
- The hand-on keys on the mark, not on the presence of an archived review, since the review row's failure exits and the fix row's changed-review exit also leave archived siblings.

## Checked by hand

No run was resumed end to end from a budget halt at the fix row.
The regression case drives the fix producer's gate-failed exit and then its next call, which is the call a resume makes.

## Merge danger

**Door:** two-way
**Blast radius:** burler
