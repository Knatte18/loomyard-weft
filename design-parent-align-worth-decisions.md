# Decide on Parent-Align for arras and tapestry after the study

`parent-align-worth-decisions` · Note · feature

Depends on: [`parent-align-worth`](design-parent-align-worth.md)

The study `docs/research/parent-align-worth.md` read 21 landed arras runs, 34 tapestry runs and 1042 darn runs for what the Parent-Align row catches and costs.

## Findings that ask for a decision

- **Drop Parent-Align from arras.**
  Every conflict it resolved (10 of 21 arras runs) recurs at Finalize's merge on the branches still readable,
  and Finalize's `finalize` gate runs every guard test its gate ran.
  It costs $0.86 and a median 6.4 minutes an arras run (1.5% of run dollars); dropping it saves about $0.30 and 5 minutes,
  since Finalize then takes on the conflicts and failures.
- **Give Weave a guard pass before or with the drop.**
  9 of the 13 Parent-Align fixer commits fixed guard tests the task broke itself, marked for `darn-guards`, `parent-align` and `finalize` alone.
  Darn-Write runs `darn-guards` as a guard pass; Weave has none, and only Darn-Write, Plan-Write and Discussion-Write accept the `guards` key today.
- **Decide whether tapestry keeps the row.**
  The records show no run-length effect: tapestry runs a median 4.2 hours to Parent-Align against arras's 2.7,
  but Parent-Align sits 0.4 to 0.5 hours before Finalize in both, and tapestry had fewer conflicts there (24% of runs against 48%).
  Tapestry runs arras's rows inline, so keeping the row for tapestry alone needs an entry gate that tells the two recipes apart.
- **Leave the merge-only option aside** unless Code-Review of conflict resolutions is wanted:
  it drew no behaviour finding on record, and it leaves guard and merge breaks to Finalize.
