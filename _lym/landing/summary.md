# Research: what review and checks caught before landing, and escapes

Adds `docs/research/review-catch-count.md` with an index entry.
It answers part of point 1 of the outside review kept in `docs/research/outside-review-2026-12-03.md`,
whose outcome line and index entry now say this count landed.
No code changes.

## What the report finds

Over 40 landed runs:

- 242 review findings were recorded fixed before landing, in 33 runs, with a median of 4 per run.
  100 are graded BLOCKING or MEDIUM and 142 LOW or NIT. 223 came from code review, 19 from plan review and none from pull-request review.
- The automated verification of a handed-off tree sent it back 29 times.
  5 of those followed a failed test run, and 16 followed no test run and a comment line-wrap or line-length finding.
- 25 of 867 recorded test runs made by a pipeline step failed.
- 17 escapes, 0.43 per run, are later bug fixes that `git blame` traces to a sampled landing.
  In 7 of them, 0.18 per run in 3 runs, the traced lines carry the defect. Each escape is listed with its reason.
- One run holds 47 of the findings and 5 of those 7 escapes.

The report states that a finding fixed does not show a one-shot agent would have made the same mistake,
so the counts are not a measured floor on what such an agent would ship.

## Design decisions

- **Window.** The sample is the 40 oldest landings from 2026-11-15 on that carry a `Lym-Landing:` trailer, all landed on 2026-11-28.
  Earlier commits on `main` carry none, and the oldest traceable runs give later fixes the longest time to appear.
- **Two escape figures.** The trace rule alone charges a landing for a fix that merely touches one of its lines.
  The report therefore gives the traced count and, apart from it, the count whose traced lines carry the defect.
  Three arguable commits are listed and not counted.
- **Failed test runs and re-prompts are reported apart**, since most re-prompts at verification ran no test
  and a failed test run may come from a session's own call of the same check.

## Merge danger

**Door:** two-way
**Blast radius:** docs
