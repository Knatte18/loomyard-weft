# Weaver batches peak above the context budget their estimates stay under

`weaver-batch-budget-overrun` · Note · bug, weaver, webster

## Seen

`docs/research/weaver-tuning-bench.md` (`83db39c3c`): three of the bench run's four batches peaked above the profile's 200k context budget,
although every batch's estimate was under it.

## Idea

Find what the batch estimate leaves out, such as the master's carried context, the files the implementer reads or the gate output it takes in,
and calibrate the estimate against the bench's measured peaks.
