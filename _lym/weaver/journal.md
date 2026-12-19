## Batch 01-measure-before, attempt 1

Before figures for the six packages are in docs/benchmarks/test-cut-landing-fabric.md; all six passed on their first tier1 call.
Its other sections (Redundancy runs, Deleted tests, After, Baseline rises) are empty headings for later cards.
Read a package's cost with jq over `lym gate report`: `.package_costs[] | select(.package|endswith("/internal/<pkg>")) | {tier,latest}`; the raw report is too long to read.
A `lym gate test` result is too long to print; `tail` of its output keeps the summary.

Reads:
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file: Before table and the empty sections later cards fill
