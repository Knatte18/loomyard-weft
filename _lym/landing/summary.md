# Study: what a second Plan-Review round catches and costs on arras runs

Adds `docs/research/arras-second-plan-review-worth.md` and lists it in the research index under burler.
The study asks whether the second Plan-Review round that the `solid` profile gives an `arras` run pays for itself.
`light` allows the plan perch one round and `solid` two, and the Code-Review perch is the same in both.
It reads only archived run records and `lym report cost`; nothing was run.

## Findings

- Ten landed `solid` arras runs had a second bounce round, from 2026-12-06 to 2026-12-15.
  Their rounds past the first raised 30 findings.
- 14 of them changed the build in ways no gate test and no routine Code-Review check was sure to catch,
  in 6 of the 10 runs, and 8 of those were high-impact.
  Examples: a fetched release installed without its digest checked,
  tent-writable files that let a tent steer what the host pushes or writes through,
  and a brokered start acting on another machine's run.
- A gate would have caught 5 (guard tests, hanging tests), Code-Review the kind of 10 (rule breaches, fixes that did not hold),
  and 1 changed nothing.
- The rounds cost $52.66 over the 10 runs: $5.27 and about 15 minutes a run, 10.6% of the run's dollars,
  and $3.76 per defect no later step was sure to catch.
  One run, `tent-git-host-runs`, carries a third of the price.
- In 9 of 10 runs round 2 still carried a BLOCKING finding when the budget accepted the plan.
- No `light` arras run with a plan review has landed, so the comparison with one-round runs could not be made;
  the report says so under its limits.

## Recommendation

Keep two plan rounds in `solid` for arras.
If arras moves to `light` by default, keep the second plan round for changes that cross a trust or process boundary,
where all eight high-impact catches came from.

## Design decisions

- Rounds that review a plan changed after it settled, by an added decision or a Weave reroute,
  run under the amendment allowance, which no profile changes.
  The study prices them separately and leaves them out of the answer.
- "No later step" is an upper bound: Code-Review saw the code after these defects were fixed,
  so whether it would have found them cannot be read from the records.

## Merge danger

**Door:** two-way
**Blast radius:** docs
