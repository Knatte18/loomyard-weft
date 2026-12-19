# List tier run figures and the slowest tests in lym gate report

`lym gate report` now answers two questions that until now needed the run records read by hand.

- **`tier_runs`** lists each tier run that a row counts in `tier_runs` or `partly_carried`, in record order.
  Each row gives the run's slug, gate key, `call_id`, tier, scope form, host, start, `wall_seconds` and `cpu_seconds`.
  One tier's wall and CPU time can now be read per host from the verb alone,
  which is what finding 1 of `docs/research/bench-tier-times-neve-septim.md` asked for.
- **`slowest_tests`** lists the slowest top-level tests per tier, slowest first, capped at 20 per tier.
  Each test comes from the newest whole-tree run that measured its package, with that run's host and start.
  An effort to cut test time can start from this list.

The run record had per-test times only for packages over their time budget,
so a `go-json` tier run's record now keeps `slowest_tests`:
the slowest top-level tests of each package the run ran whole and passed, up to the same five per package a budget finding names.
The counter already measured these times, so this adds no new measurement.

## Design decisions

- **CPU seconds come from what the record already holds.**
  `cpu_seconds` sums the user and system time in the record's `package_costs`.
  The research report computed its CPU figures the same way.
  This figure exists for local runs and farm runs alike, because farm output streams back through the same counter.
  It leaves out builds, `go vet` and packages that print no cost line.
  A record with no package cost, such as one from a call whose words after `--` filter the tests, has no `cpu_seconds`.
  The shell's rusage was not used: a farm run's record could not carry it without a change to the farm protocol.
- **Whole-tree run** means a record of scope form `all` that is not a guard step and reuses no earlier pass.
  Explicit targets, the diff scope and any narrowed tier record another scope form, so they never feed `slowest_tests`.
- **The record keeps test times only for whole packages.**
  A run whose words after `--` filter the tests (`-run`, `-skip`, …) or change their cost (`-race`, `-short`, `-count` other than 1, …) keeps none.
  This is the same rule the cost ratchet uses to decide which runs measure a whole package.
  Because each package keeps at most five tests, a tier's top 20 can leave out a test from a package that has more than five tests in it.
- **`docs/research/bench-tier-times-neve-septim.md`** stays `open`.
  Its preamble and index entry now say finding 1 is acted on and findings 2 to 4 are still open.

## To check by hand

- Run `lym gate report` on a hub after a `finalize` call has run on this build.
  `slowest_tests` fills only from records this build writes, so older records add nothing to it.
- The package tests and the budget integration test that now asserts `slowest_tests` were left to the verify run.
  This session ran none of them.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
