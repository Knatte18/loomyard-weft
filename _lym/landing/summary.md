# Halt the fix row at once on a failure no fix mends

## What changes

When the fix row's verify call fails only on a cost baseline or a time budget, the run now halts at that row.
Before, the row re-prompted and the run went on through further review and fix rounds,
whose later halts never named the baseline or the step that settles it.

- When the review holds no fixer work, `burlerengine.Fix` runs the check entries before any spawn
  and stops at the first one that fails terminally.
  It writes a fixer report stating that nothing was fixed, and returns a skipped result whose failed check holds the stop's findings.
  With fixer work, the fixer is spawned and the terminal stop reaches the producer through the fixer's own check result.
- `BurlerFixProducer` turns such a result into a halt that names the stop, the log's path and the way forward.
  The halt is returned even when the context is cancelled, so the run blocks on the stop.
- A budget stop whose fixer report passes its check keeps the whole round, so a resume hands the finished fix to judgment.
  Any other stop, a missing or failing report, or a tree no test judged archives the fixer report alone,
  so a resume runs the fixer again over the same review.
- The verify step's findings now carry each budget finding's package with its measured and allowed counts,
  read from the log through the new `gateslot.BudgetFindingLines`.
  `verifytree.BudgetStopLead` names the shared opening words of a budget stop, so the producer can recognise one.
- A halt of the fix row names the resume verb, and its refusals name the goto and resume verbs, that serve the run's recipe.
  `BurlerHalfDeps` and the recipe environment gain `GotoVerb` and `ResumeVerb`, empty meaning the loom verbs.
  A batten run sets `lym shed goto <slug>`, since `lym loom goto` is refused for it.
  The darn, sampler and arras recipe comments describe the halt.

## Decisions

- The stop is judged on the check result's terminal flag, so any future terminal failure takes the same path as a budget stop.
- The halt keeps the accepted review, so no new review round is paid for a failure that review cannot mend.
- The stop text in the halt's reason ends with the log's path, taken from the `Full log:` line,
  because the findings file is removed with the run directory.

## To check by hand

- `terminalGateStop` in `internal/shedadapters/burlerfix.go` finds the log's path only in a `Full log:` line;
  a reason without such a line loses the path.
- A budget stop that keeps the round passes the report through `fixerReportPasses`,
  which runs the fixer-report check outside the check entries and so skips the entries that normally precede it.
- `Fix` takes the skip path on a terminal stop when the review held no fixer work;
  check that no review with only deferred or disputed findings loses its fixer.
- For a stop on a tree no test judged, the halt says the accepted review is kept
  while archiving the fixer report, and its resume text should read the same in both.
- Reproduce the originating case: raise a package's cost baseline past its allowance in a batten run, and confirm the halt names
  the package, its counts, `lym gate baseline raise` and the resume verb `lym batten run <slug>`.
  The goto verb appears only in the refusals built by `wayForward()`, not in the halt.

## Merge danger

**Door:** two-way
**Blast radius:** burler
