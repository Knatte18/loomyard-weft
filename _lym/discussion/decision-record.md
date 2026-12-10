## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-10): Widen the study to the whole Code perch, darn included

Decision: Besides the arras question, answer for darn runs too, the up to 40 darn runs of the same weeks: what each Code-Review round finds, round 1 against round 2 and later, real defects against test-shape, style and scope requests; which reviewer lenses find real defects and which find little; and what a narrower perch would have lost on the same runs: fewer rounds, fewer lenses, a cheaper reviewer model. End with a recommendation per recipe for a cheaper perch. Records only, the same cap.

Rationale: The operator finds the perch strong but slow and very expensive: code review and its fixer cost about 2,260 USD in the week of the 2026-12-02 spend study, more than the darn writer.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
