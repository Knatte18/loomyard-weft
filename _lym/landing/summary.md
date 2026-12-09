# Study lens overlap per fan and whether the fans can shrink

Adds the study `docs/research/lens-fan-overlap.md`, with its scripts and data under `docs/research/lens-fan-overlap/`, and lists it in the research index.
No lens, fan or code changes.

## What it measures

Over 40 runs of 2026-12-02 to 2026-12-08, every review, fix and writer lens fan
(`review-code`, `review-plan`, `review-discussion`, `fix-code`, `fix-plan`, `fix-discussion`, `twill-discussion`, `twill-plan`) is read round by round.
Each distinct finding is listed once with every lens that raised it and whether it survived the handler, fixer, bouncer or arbiter.
`tally.py` counts, per lens, the findings it raised, those another lens also raised, those that survived, and those that survived with no other lens raising them.
It also finds the best lens subset of each size.

## Results

- In every fan, each lens raised surviving findings that no other lens of its fan raised, so no lens can be dropped with today's texts at no loss.
- Overlap runs from 6% of lens findings in `review-code` to 39% in `review-discussion`.
  Even there, the least unique lens, `existing-paths`, raised 14 surviving findings alone, 10 of them BLOCKING or MEDIUM, over 22 rounds.
- `fix-code` is the one fan the findings support shrinking: `fix-affected-set` raised only 4 surviving findings alone over 32 fixer rounds, all LOW.
  The report proposes a three-lens `fix-code` with a new `fix-code-consistency` lens that takes over the set re-run, with its text.
  The cut is one fork in four per Code-Review fixer round, at most about $74 a week at the spend study's figures.
- 69 of 128 `fix-code` forks and 32 of 96 `review-code` forks found nothing.
- The darn writer's subagents split distinct work and are no lens fan, so overlap does not apply to them.

## Design decisions

- The discussion fans run only in motif runs, which end in an approved design rather than a landing;
  their 11 runs are read at the archive taken on approval.
- The plan fans ran in six runs that week; one, `keep-landed-run-records`, stopped before landing and is kept so that `twill-plan` reaches five runs.
- Matching findings across lenses is a judgement made by one Sonnet agent per batch of runs, under the rules in `judge-brief.md`.
  `items.tsv` holds every judgement, so a reader can check or re-tally any figure.
- The proposed lens rewrite goes to a change of its own, as asked; this change ships only the study.

## Merge danger

**Door:** two-way
**Blast radius:** docs
