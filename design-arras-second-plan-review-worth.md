# Measure what a second Plan-Review round on arras catches and costs

`arras-second-plan-review-worth` · Task · research, loom, report · starting · Worktree-Create

## Question

Does a second Plan-Review round on an `arras` run pay for itself?
Profiles `light` and `solid` differ for `arras` only in the plan perch: `light` allows one round (`max_bounces` 1, hard cap 2), `solid` two (`max_bounces` 2, hard cap 3).
The Code-Review perch is the same in both.
The operator expects the second round to cost more than it catches,
since the plan writer's fan-out already cross-checks its own work,
and the gates, now fast on the farm, catch what the code gets wrong (operator, 2026-12-15).

## Method

Read only what landed runs recorded; run nothing.

- Take every landed `arras` run whose plan perch went past one round, from the run records in the Bolt checkout and `lym report cost`.
- For each, list the findings of the second plan round and later, and sort each as:
  - caught nothing the first round missed;
  - a finding a later step would have caught anyway: Code-Review, a card's gate or the plan-level gate;
  - a finding that changed the build in a way no later step would have caught.
- Price the extra rounds: dollars and hours spent past the first plan round, from `lym report cost`.
- Compare with the `arras` runs on `light` that stopped after one round: did their Code-Review or gates find more?

## Cap

Every landed `arras` run on this hub's board history; no new runs, no trials, no models called beyond the writer itself.

## Report

A report under `docs/research/` with the table of runs, the sorted findings and the price,
and a recommendation: keep two plan rounds in `solid`, drop to one, or change the plan perch another way.
