# Code-Burler-Fix fails with 'round 1 has no accepted review' after a stuck Code-Burler-Review routed to it

`burler-fix-no-accepted-review` · Task · bug, burler, shed · draft

Depends on: [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md), [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md), [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md), [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md)

Imported from [issue #496](https://github.com/Knatte18/loomyard/issues/496).

What happened: in one run, Code-Burler-Review ended stuck and was routed to Code-Burler-Fix, after a goto back to Code-Burler-Review. Code-Burler-Fix then halted failed (anomaly producer-hard-failure), twice in the same run:

```
shedadapters: Code-Burler-Fix (burler-fix): round 1 has no accepted review; way forward: run "lym loom goto --to Code-Burler-Review", then "lym loom resume", in the task worktree
```

History around it:
- Code-Burler-Review / stuck / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck
- Code-Burler-Review / goto
- Code-Burler-Review / stuck / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck

Earlier the same row halted blocked with "bounce budget exhausted for Code-Burler-Fix", so the failures may follow a resume or goto that kept stale round state.

Why abnormal: the review row routed to the fix row, so the fix row should find that review. The suggested way forward (goto Code-Burler-Review, resume) is the step the run had already taken once.

What to do: check how the fix row decides a round has an accepted review after a goto or a resume, and whether a review routed stuck to the fix row is recorded as accepted for that round.

Provenance: loomcli-core-landing-wiring/loom-halt-3.md, loomcli-core-landing-wiring/loom-halt-5.md, loomcli-core-landing-wiring/loom-halt-2.md, loomcli-core-landing-wiring/loom-halt-4.md