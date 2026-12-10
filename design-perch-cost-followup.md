# Drop the code-tests lens and run the Code perch for one round

`perch-cost-followup` · Task · enhancement, lenses, burler, profiles · starting · Worktree-Create

## Decision (operator, 2026-12-10)

Act on the recommendation of `docs/research/arras-code-perch-yield.md`, for every recipe with a Code perch:

- Remove the `code-tests` lens from the Code perch.
  In the study it found no defect in 209 findings; every one asked for more or stricter tests,
  and the operator wants fewer, broader tests.
- Run the Code perch for one round: the study found a second round adds almost nothing.

Keep the reviewer models as they are.
Update the docs and tests that state the lens set or the round count.
