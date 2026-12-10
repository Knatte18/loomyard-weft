# Study what the Code perch finds on plan-reviewed arras runs

`arras-code-perch-yield` · Task · research, loom · starting · Worktree-Create

## Question (operator, 2026-12-10)

Can the Code perch be dropped for arras runs whose plan was reviewed?
In such a run Discussion and Plan have both been reviewed and the implementer's gates have passed
before Code-Review starts.

## Study

Read every archived landed run of the arras and tapestry recipes whose Plan row ran a plan review,
with `lym report landed` and the kept records it extracts.
For each run, from its Code-Review rounds:

- the findings per round, by severity, and how many the Code-Bouncer kept as blocking;
- what each blocking or fixed finding was:
  a real defect the plan review and gates missed, a test-shape or style request, or a scope question;
- the cost in dollars and the wall time of the Code perch, reviewers, fixers and bouncer together,
  against the whole run, from `lym report cost` and `lym report timing`.

Compare with the same figures for darn runs of the same weeks, which have no plan review.

## Answer it gives

Whether the Code perch on a plan-reviewed arras run finds defects the plan review and gates do not,
how often, and at what cost;
and a recommendation: keep it, drop it, or narrow it, such as one round or one lens.

## Cap

Records only: no runs, no trials, no gate calls.
Every archived arras and tapestry run with a plan review, and the darn runs of the same weeks, up to 40 darn runs.
The writer commits its report under `docs/research/` and its index entry.
