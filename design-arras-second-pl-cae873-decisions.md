# Decide on the arras plan perch after the second-round study

`arras-second-pl-cae873-decisions` · Note · feature

Depends on: [`arras-second-plan-review-worth`](design-arras-second-plan-review-worth.md)

Report: `docs/research/arras-second-plan-review-worth.md`.

On the 10 landed `solid` arras runs with a second Plan-Review round, the round raised 30 findings.
14 changed the build in ways no gate or routine Code-Review check was sure to catch, 8 of them high-impact,
for $5.27 and 15 minutes a run (10.6% of the run's dollars), $3.76 per such defect.
A gate would have caught 5, Code-Review the kind of 10, and 1 changed nothing.

Findings that ask for a decision:

- Keep two plan rounds in `solid` for arras; the study recommends it, against the expectation that the round costs more than it catches.
- If arras runs move to `light` by default (as `raddle-arras-only-when-needed` weighs), keep `solid`, or its second plan round,
  for runs whose change crosses a trust or process boundary: all 8 high-impact catches came from tent, broker, release and farm runs.
- No `light` arras run with a plan review has landed, so what one round leaves to Code-Review and the gates is unmeasured;
  decide whether to measure it once such runs land.
