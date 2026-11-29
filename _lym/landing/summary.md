# Research: bench one-card Weaver, led by Haiku, against Webster

Adds `docs/research/weaver-bench-revised.md`, a report on four runs of the `board-viewer-server` plan, with the four code reviews in `docs/research/weaver-bench-revised-reviews/`.
The runs are Webster at its defaults, and Weaver with one card per batch led by `haiku[medium]`, `haiku[high]` and `sonnet[medium]`.

| Implementer | Wall time | Dollars | Review findings (blocking) |
|---|---|---|---|
| Webster | 68m18s | $10.72 | 17 (1) |
| Weaver, `haiku[medium]` | 150m14s | $5.91 | 25 (3) |
| Weaver, `haiku[high]` | 128m22s | $7.29 | 26 (3) |
| Weaver, `sonnet[medium]` | 73m12s | $13.28 | 23 (1) |

`haiku[medium]` is cheaper but not faster.
It stays the slowest with all waiting for a test slot taken out, because it writes far more output per card than Sonnet.
All Haiku batches passed 100k context, where its price per token rises.
Every batch passed on its first rung.

The report splits each run's wall time into model calls, test runs, slot waits and the rest, and gives per-card and per-batch figures.
Its recommendation is to keep Webster as the default implementer and to drop `haiku[high]`.
It finds that a rerun on an idle machine is not needed for the speed verdict.

## Design decisions

- Wall times depend on machine load, and the runs went two at a time under unequal load, so the comparison leads with attempts, tokens and context.
- Each configuration ran once on one plan; the findings counts alone decide nothing.

## Merge danger

**Door:** two-way
**Blast radius:** docs
