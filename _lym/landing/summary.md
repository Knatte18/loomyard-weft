# Settle a batch prefix on a passing probe of the chain's failed tests

When a landing batch's chain of commits fails its landing gate, Finalize bisects the chain to the run that broke it.
Each prefix the bisection gates first runs the chain's failed tests alone, the probe.
A probe that failed again already stood for the prefix's gate as a failure.
A probe that passed fell through to the whole landing gate on that prefix, under the parent lock.

That whole gate judged nothing new.
The chain's whole gate failed on the probed tests alone, so it had already passed every other test over each prefix's work.
In the case that showed this, a chain of three runs whose last run broke `TestCLIForm_EveryCommand` held the parent lock for two extra whole gates of about five minutes each.
Five other runs were queued for the same lock meanwhile.

`gateChainCommit` now takes a passing probe as the prefix's pass and runs no whole gate for it.
A probe that fails on a test it did not probe, times out or judges nothing still leaves the whole gate to run, as before.

## Design decisions

- A probe only exists when the chain's failure report names every failure as a Go test that runs alone.
  A build, vet or lint failure, or a package failed outside a test, gives no probe, so such a chain's prefixes still run the whole gate.
- The pass is judged over the chain's tree, not each prefix's own tree.
  A prefix could fail a test that a later commit in the same chain fixed, and that prefix would now land without the whole gate catching it.
  Each run's own gate already passed its work before it queued, so this takes two runs that break and mend the same test, landing in one batch.
- In the case that showed the problem, the first rerun of the failed test on the full chain failed again, so the chain's failure was real.
  The repeated whole gates came from the bisection's prefixes, not from the rerun of a flaky test, so the fix is in the bisection.

## Tests

`TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns` changes its `ProbePasses` row: a passing probe runs no whole gate and yields a pass, even when the whole gate would fail.
The row that pinned a whole gate failing after a passing probe goes, since that path no longer exists.

## Merge danger

**Door:** two-way
**Blast radius:** landing
