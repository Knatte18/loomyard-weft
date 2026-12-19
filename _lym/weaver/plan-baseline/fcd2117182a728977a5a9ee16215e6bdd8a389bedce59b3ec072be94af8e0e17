# Card 39 — measure-after

**Edit:**
- `_lym/landing/test-cut-figures.md`

**After:**
- `5-sheddriver-cut`
- `9-shedrecipe-cut`
- `16-shedengine-cut`
- `23-shedverbs-cut`
- `31-loomshed-cut`
- `38-shedadapters-cut`

**Intent:** Record each package's after figures (D7) and hold them to D6.

Run the run's last whole-package `tier1` gate call over the six packages:
`lym gate test --wait --no-carry --tier 1 ./internal/shedadapters ./internal/loomshed ./internal/shedrecipe ./internal/shedengine ./internal/shedverbs ./internal/sheddriver`,
noting its start, then take each package's `tier1` row from `lym gate report --slug test-cut-shed`'s `package_costs`.
Fill `## After` of `_lym/landing/test-cut-figures.md` with one row per package beside its before row:
test lines (`wc -l` over its `*_test.go`), top-level tests other than `TestMain`, and the `tier1` git calls, processes, measured time and host of the row.
A cost counts only when its row's measured time is later than the call's start; a package that holds no `tier1` test states 0 git calls and processes with that reason.

Each package ends with fewer test lines than at the merge base, no more top-level tests, and `tier1` git calls and processes at most its before figures;
each cut card already held its package to these before it ended.
A package past one of them here, or a CPU time the gate finds past its allowance, is fixed by a follow-up card inserted after this one with `lym loom insert-card`,
which trims a flow or deletes a further covered test; never by `lym gate baseline raise`.

**ImpactSummary:** One record file gains its after table; no code changes.
