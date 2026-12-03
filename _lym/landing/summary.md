# Research: what running Weaver's batches in parallel would save

Adds `docs/research/weaver-parallel-study.md` and its index line in `docs/research/README.md`.
Documentation only.

The study asks how much implementer wall time running independent batches in parallel worktrees would save,
and how much more a batcher packing for width would reach.
It reads the records of the four landed Weaver runs that exist,
and compares their serial batch time with the longest dependency chain over batches and over single cards,
using the graph `internal/batcher/dag.go` derives.

| | Minutes | Gain over serial |
|---|---|---|
| Serial batch time | 260.4 | |
| Batch-level floor | 232.7 | 27.7 (10.6%) |
| Card-level floor | 188.5 | 71.9 (27.6%) |
| Card-level floor, corrected | 213.2 | 47.2 (18.1%) |

The correction removes a false gain: the card graph gives a closing measurement card no dependency,
so the uncorrected floor runs it beside code it is meant to measure.
Card times are estimates, each batch's time shared equally over its cards.
The floors leave out the merge of parallel worktrees, contention for the test slots and CPU load.

The report's verdict is that parallel batches are not worth building now.
If they are built anyway, it recommends keeping the `dag` batcher with at most two batches at once,
and first giving plans a way to say that a card runs after all others.

## Merge danger

**Door:** two-way
**Blast radius:** docs
