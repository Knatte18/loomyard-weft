# Card 1 — measure-before

**Create:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Intent:**
Record the before figures D8 sets for the six packages, before any card edits a test of them.

1. For each of `internal/landingshed`, `internal/fabriccore`, `internal/fabricengine`, `internal/fabriccli`, `internal/pairteardown` and `internal/gitrepo`, one at a time,
   run one whole-package call `lym gate test --no-carry --tier 1 ./internal/<package>` on the unchanged tree and note its start time.
   Right after each call, read `lym gate report --slug test-cut-landing-fabric` and take `latest.git_calls` of the package's tier 1 row in `package_costs`,
   with the call's count of tests run and its start time.
   A call records a package's cost only when that package passes (`packageCostRow` in `internal/gatecli/report.go`, `checkCosts` in `internal/gatecli/ratchet.go`):
   a package that fails runs once more before its figure is read, and a package that fails again is named in the file with no figure.
   `internal/fabriccore`'s tests are tier0, so its tier1 git calls are stated as none.
2. Count each package's test lines with `wc -l` over its `*_test.go` files and its top-level test functions other than `TestMain` with `grep '^func Test'` over the same files.
3. Write `docs/benchmarks/test-cut-landing-fabric.md` (new) with a `## Before` table, one row per package: test lines, top-level tests, tier1 git calls, the call's test count and start time.
   Below it leave three empty headings that later cards fill:
   `## Redundancy runs` (card 19), `## Deleted tests` (the cut cards) and `## After` (card 24), plus `## Baseline rises`, where each card that runs `lym gate baseline raise` adds a line naming the package, the new tests and the reason.
   The file is the source the `Describe` writer copies into the change description; it states no wall-second target.

This card changes no code and adds no test.

**Commit:** 1: Record the before figures of the six packages
