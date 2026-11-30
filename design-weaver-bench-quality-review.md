# Bench the tuned Weaver again, with a review of the result

`weaver-bench-quality-review` · Task · enhancement, weaver, report · running · Friction-Reflect

## Seen

The bench of 2026-11-30 (`docs/research/weaver-tuning-bench.md`) ran the tuned Weaver once on one plan, `board-viewer-server`.
Its result was not reviewed, so it says nothing about quality.
Three of its four batches peaked over the `dag` profile's 200k budget (up to 295k), though every estimate was under it.
`05c5135c2` then refitted the `dag` weights to that run's measured peaks; under the new weights all four of its batches estimate over budget and would be split.
No run with the new weights has been measured.

## Operator decision (2026-11-30)

Run one more Weaver bench.
It also checks the refitted `dag` weights: how many batches the batcher makes, and each batch's estimate against its measured peak and the 200k budget.

## Idea

Run the tuned Weaver with shipped defaults on one other landed plan, one run, and review the result against the landed code.
Report cost, batches, estimated against peak context per batch, test time, and what the review found.
Compare the batch count and cost with the earlier tuned run, to show what the refit's smaller batches cost.
Cap: one plan, one Weaver run, one review; no Webster run unless its figures for that plan are not already recorded.
