# Bring the overview's opening and `lym loom --help` up to date

The opening of `docs/overview.md` and the `lym loom --help` text had fallen behind the code and the README.
Only prose and one help string change; no behaviour changes.

- The overview now opens by saying what Loomyard does and how `lym`, its modules and its background processes fit together.
  Principles 1 and 3 no longer say that orchestration is still to come or that there is no daemon.
- `lym loom --help` says the rows come from the recipe the run's seed records, and gives the main steps of `tapestry` in order.
  It no longer names a `Publish` row or puts `Preflight` ahead of Discussion.
- `docs/research/overview-and-loom-help-stale.md` records each stale statement and what holds, and the research index links it.
  It also lists related stale text that is left as it is.

Design decisions:

- Principles 1 and 3 are updated with the opening, because they carried the same claims and the opening links to them.
- The help text leaves out the drift and plan-split rows, which are skipped unless their settings turn them on.

## Merge danger

**Door:** two-way
**Blast radius:** docs
