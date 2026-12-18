# Halt a fix round whose verify stops on a cost baseline

A review segment's fix row (`BurlerFixProducer`) now halts the run at its own row when the fixer's verify check fails terminally,
on a stop no code change mends: test packages over their time budget or cost baseline, or a run no test judged.
The halt's reason is the check's own stop on one line: the package, its measured and allowed counts,
and the way forward, which for a cost the change must raise is the baseline-raise command.

Before, such a failure took the path of an exhausted check.
The fix row archived the round's review, fixer report and acceptance record and returned a counted Stuck.
The segment's Bouncer answered with a fresh review round, and later fix passes ended on "round 1 has no accepted review" or an exhausted bounce budget.
None of those halts named the cost baseline, so the cause had to be dug out of the run's history.

## Design decisions

- The halted round keeps its review, fixer report and acceptance record.
  Once the stop is settled, a resume re-enters the fix row, which finds the complete, unjudged round and hands the finished fix to the Bouncer for judgment.
  No reviewer or fixer runs again.
- The halt is not a bounce and carries no stuck cause, since no fresh review round settles it.
  A check that fails after its re-prompts, with no terminal stop, keeps the old path: archive the round and review afresh.
- The halt's reason keeps only the first paragraph of the check's findings, where the stop and its way forward stand;
  the log quotes that follow are left in the check's log.
- The way forward of the other fix-row refusals still names the loom goto verb.
  The halt above needs no goto, so a run driven through batten is no longer sent to a verb it refuses on this path.
  Naming each recipe's own goto verb in the remaining refusals is left for a follow-up change.

## Merge danger

**Door:** two-way
**Blast radius:** shedadapters
