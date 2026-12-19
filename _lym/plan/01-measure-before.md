# Card 1 — measure-before

**Create:**
- `_lym/landing/test-cut-figures.md`

**Intent:** Record each of the six packages' before figures, as D7 says, before any card changes them.

Run one whole-package `tier1` gate call over the six packages on the unchanged tree:
`lym gate test --wait --no-carry --tier 1 ./internal/shedadapters ./internal/loomshed ./internal/shedrecipe ./internal/shedengine ./internal/shedverbs ./internal/sheddriver`.
Note the time the call starts.
Then read `lym gate report --slug test-cut-shed`'s `package_costs` and take each package's `tier1` row.

Write `_lym/landing/test-cut-figures.md` (new) with one `## Before` table, one row per package:
the package, its test lines (`wc -l` over the package's `*_test.go` at the merge base),
its top-level test count other than `TestMain` (`grep '^func Test'` over the same files),
and its `tier1` git calls, processes, measured time and host from the row.
A row counts only when its measured time is later than the call's start;
for a package whose row is older, take the newest `tier1` row of `lym gate report` without `--slug` measured before this card,
and write that row's figures with its measured time and host, marked as the fallback row.
A package with no `tier1` row at all states 0 with the reason.
A call that fails on the unchanged tree runs once more; a package whose tests still fail takes its row by the fallback rule above, and the file names the failure beside that row.

Leave a `## After` heading and a `## Deleted tests` heading empty below the table:
the measure-after card fills the first, and each package's cut card adds its section to the second.
The `Describe` writer copies the file's tables into the change description.
