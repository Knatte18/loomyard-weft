# Study what Code-Review finds on plan-reviewed arras runs and darn runs

Adds the study `docs/research/arras-code-perch-yield.md` and its entry in `docs/research/README.md`, under burler.
It asks whether the Code-Review perch can be dropped on arras runs whose plan was reviewed,
and how a cheaper perch would look on darn runs too.

The study reads archived run records only.
It covers 35 landed plan-reviewed runs (34 `tapestry`, 1 `arras`) of ISO weeks 45 to 49,
and 40 landed darn runs of the same weeks, eight a week.
It extracts 594 Code-Review findings, classes each as a defect (with an impact) or a test, docs, convention or scope request,
and joins them with each run's usage records and `lym report timing`.

## Findings

- On plan-reviewed runs the perch found a high- or medium-impact defect that the plan review and gates had missed in 21 of 35 runs,
  and a high-impact one in 4.
  It costs $8.28 a run, 13% of the run's cost.
- On darn runs it found such defects in 22 of 40 runs, also 4 high-impact ones,
  for $5.35 of a $10.82 run, half its cost.
- The code-tests lens raised 209 findings and no defect, while being a third or more of what the fixer fixed.
- The code-correctness lens found 58 of the 93 high- or medium-impact defects; the code-scope lens is small but sharp.
- A second round found no new defect on plan-reviewed runs.
  On darn runs it found one high-impact defect, which round 1 had raised and its fixer had deferred.

## Recommendation the study makes

Keep the perch on both recipes, with one round and no code-tests lens.
On these runs that would have saved about a quarter of the perch's cost,
about $2.30 a plan-reviewed run and $1.43 a darn run,
and lost no defect but the one deferred darn finding.
The study keeps the darn reviewer on Opus until a matched model comparison runs:
the Sonnet-reviewed darn runs it read are earlier and confounded with the rubric of their week.

## Design decisions

- The darn sample is eight landed runs a week, evenly spaced by landing time, from the weeks the plan-reviewed runs landed in.
  The cap of 40 darn runs allowed no more.
- Findings were classed from their text by a reader that did not open the code.
  The report says so, and states that the class records what a finding claims.
- The report is one file and holds no scripts.

## Merge danger

**Door:** two-way
**Blast radius:** docs
