# Study: what Parent-Align catches and costs on arras and tapestry runs

Adds `docs/research/parent-align-worth.md` and lists it in the research index under the loom topic.
The report reads archived run records and the code repository's history, and no run, trial or gate call was made.
It answers whether the arras recipe still needs its `Parent-Align` row, which merges the parent's tip and gates the merged tree before Code-Review,
given that Finalize merges and gates again and darn lands with no such row.
It reports on arras and tapestry apart, since tapestry runs arras's rows inline and its runs last longer.

## Findings

- Parent-Align resolved a conflict in 10 of 21 arras runs and 8 of 34 tapestry runs.
  On the 11 arras task branches still readable, each conflict it resolved recurs in the same files
  when the task's pre-merge head is merged with the parent tip Finalize landed on.
- Its gate failed in 8 of the 15 arras runs with kept fixer reports, and the fixer made 13 commits:
  9 fix guard tests the task broke itself, which no earlier arras gate runs, and 4 fix what the merge broke.
  Finalize's gate runs the same guard tests.
- Code-Review raised two findings on those commits in 15 runs, neither a behaviour defect.
- After Parent-Align, Finalize still resolved a conflict in 5 of 21 arras runs; darn's Finalize, with no Parent-Align, did in 10% of 1042 runs.
- The row costs $0.86 and a median 6.4 minutes an arras run, 1.5% of run dollars, and $0.88 and 6.2 minutes on tapestry.
  Dropping it would save about $0.30 and 5 minutes an arras run.
- Run length does not change the answer: tapestry reaches the row later, but in both recipes it sits 0.4 to 0.5 hours before Finalize,
  and tapestry had fewer conflicts there.

## Recommendation

Drop the row from arras, as darn has, and give Weave a guard pass like Darn-Write's, so the task's own guard breaches are still fixed before Code-Review.
Keeping the merge without the gate is weaker.
Tapestry shows no run-length reason to keep the row.
Keeping it for tapestry alone needs an entry gate that tells the two recipes apart, because the row is defined once in `arras-recipe.yaml`.

## Design decisions

- Arras runs from before the recipe's rename from `jacquard` are counted as arras.
- Landings are squash commits, so conflict checks cover only the task branches whose tips the code repository keeps.
  Tapestry's figures are session counts and row times.
- Two arras runs waited 36 hours in the row for no recorded cause, and they are left out of its minutes.

## Merge danger

**Door:** two-way
**Blast radius:** docs
