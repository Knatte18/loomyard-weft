# Bench lean arras against darn on two landed tasks

Adds the study `docs/research/lean-arras-vs-darn-bench.md`, its two blind-review verdicts under `docs/research/lean-arras-vs-darn-bench/`, and its entry in the research index's loom section.
No code or config changes.

## What the study found

Two landed darn changes were built again from their pre-landing commits, once by an Opus darn writer and once by the arras recipe with the `lean` profile's values (a one-shot Opus plan with no lens forks or plan review, then Weaver on Sonnet).

- Lean arras cost more on both: $5.23 against $3.38, and $7.06 against $3.61.
  Its Opus plan alone cost 82% and 105% of the whole darn run.
- It took 2.6 and 3.1 times as long: 20m30s against 7m56s, and 32m31s against 10m31s.
- All four results passed the unit, integration and slow test suites of the packages they changed.
- A blind Opus review preferred darn on `timing-report-implementer-split` (28 to 24 of 40), where lean arras changed both implementers' persisted batch state for a report question.
  It preferred lean arras on `raddle-proposal-checks` (30 to 26), where darn's result carried two MEDIUM defects and weaker tests.
- The study concludes that lean arras is no cheaper substitute for darn on changes of 200 to 800 Go lines, and that whether its plan buys quality on tasks of many separate checks needs more tasks than two.

## Design decisions

- The two tasks were drawn in a fixed hash order from the darn runs landed 2026-12-02 to 2026-12-08 with 200 to 800 changed Go lines, passing over three whose fix needs a live session, outside files or GitHub; the report names them.
- Each rebuilt run got the task's stored entry text plus one added note, the same in every run, saying later commits do not overtake it, so no writer stopped on seeing the landed change.
- The arras runs could not start without a stored record on a board entry, so each got a hand-written first status file, as the 2026-11 plan-split bench did; the report's method section states this.
- One darn run stopped after its writer had committed, and a second writer session ran that added nothing; its cost ($0.83 with the stop's settling) is left out of the arm and named in the report.
- The darn writer also writes a change description, which arras leaves to a later step, so the darn cost holds work the arras cost does not; the report says the gap is if anything wider than shown.
- Each run is one sample and each task had one reviewer, which the report states as the study's limit.

## Merge danger

**Door:** two-way
**Blast radius:** docs
