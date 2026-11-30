# Bench the tuned Weaver again, with a review of the result

`weaver-bench-quality-review` · Note · enhancement, weaver, report

## Seen

The bench of 2026-11-30 (`docs/research/weaver-tuning-bench.md`) ran the tuned Weaver once on one plan, `board-viewer-server`.
Its result was not reviewed, so it says nothing about quality.
Three of its four batches peaked over the `dag` profile's 200k budget (up to 295k), though every estimate was under it.

## Operator decision (2026-11-30)

Run one more Weaver bench.

## Idea

Run the tuned Weaver with shipped defaults on one other landed plan, one run, and review the result against the landed code.
Report cost, batches, estimated against peak context per batch, test time, and what the review found.
Cap: one plan, one Weaver run, one review; no Webster run unless its figures for that plan are not already recorded.
