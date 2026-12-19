# Card 14 — reportengine-deletions

**Edit:**
- `.scratch/test-redundancy-test-cut-gate-report.md`
- `.scratch/test-cut-gate-report-figures.md`
- `internal/reportengine#TestRenderTimingMarkdown`
- `internal/reportengine#TestRenderMarkdown`
- `internal/reportengine#TestComputeTiming`

**Uses:**
- `internal/reportengine#TestToldGeometryInvariant_AllowlistOnly`

**After:**
- `1-gatecli-rig`
- `11-gatecli-deletions`
- `13-reportengine-tables`

**Intent:** Cut what D5 deletes from `internal/reportengine`, working from the redundancy run (D6), then record D7's after figures. Production code does not change (D1).

Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/reportengine -out .scratch/test-redundancy-test-cut-gate-report.md` first, the one file D6 names;
the run splices its own package's section into it beside `internal/gatecli`'s, and the card judges from what its own run writes. The file is not committed.
When the run fails or writes no section, it is run once more; when that fails too, the card judges from the plan-time run below, and the change description says the card's own run did not complete.
The run at plan time listed four removable candidates.
Card 13 folded three of them into its tables: the code-subdir segments test, the batten-status read test and the records-walk test.
The fourth, `TestToldGeometryInvariant_AllowlistOnly` in `seam_enforcement_test.go`, D5 keeps.
`TestLandingJoiner_HoldsNoParsedBoard` is kept by its marker. No test lacked coverage.
A run on the tree as this card finds it that lists another candidate leaves it as it is, and the change description names it.

- **`TestRenderTimingMarkdown`** drops its checks of fixed text: the order of the four `HeadingTiming*` headings, the "no data" of the empty report's sections, the column names and the `- sleep: ` prefix.
  It keeps every value Go fills: the runs, in-flight and findings counts, each duration, the attempt figures, the phase median rows, the bucket sleep, the settler rows and the recipe.
- **`TestRenderMarkdown`** drops its checks of the `# Convergence report` title, the `- since: ` line, the order of the four headings and the fixed words,
  and keeps each week's wakes, fresh-fix, rounds and stop rows as Go fills them, the "no data" of a week without stop classes and of a nil fix share included, since those are values Go chooses per row.
- **`TestComputeTiming`** loses the row "a landed run's arbiter attempt spawned before the span has its time absent, a finding naming its directory and a count of one":
  the row "a landed run's arbiter attempts spawned at and after its last row …" reaches the same outside-the-span branch in `internal/reportengine/timingwaits.go` with the same outcome, a time-absent attempt, a finding and a count.
  That row gains the check that its outside-the-span finding's `File` is the arbiter directory, the one check the dropped row held alone.
  The rows that leave a branch out with no finding stay, though their checks match:
  "the records branch itself and a branch no pair name parses …" is left out on its name before any read of its commit,
  while "a live pair not seeded yet, or seeded to another recipe …" is left out once its seed and status are read, a later branch.

**After figures, last.** Once the cut above is done, the last change of the plan:
- Per package, the test lines (`wc -l` over the package's `*_test.go`) and the top-level test count other than `TestMain`, on the tree as it stands,
  counted as card 1 counts, the fixture source strings left out.
- The before lines and top-level counts read again at the merge base the landing has as it stands now, as card 1 read them;
  when they differ from card 1's, the change description states the new ones, since that is the base the landing compares against.
- Run `lym gate test --tier 1 --no-carry --host local ./internal/gatecli` in the foreground, on the host card 1 used.
  A failed call is run once more; when that fails too, ask the parent with `lym creel post --parent --expect-reply`, naming the failing tests, and state no after cost figures until it answers.
- Right after the passing call, read from `lym gate report --slug test-cut-gate-report` the same figures and evidence card 1 read:
  the `latest` git calls and processes of `internal/gatecli`'s `tier: 1` row, the call's skipped-test count, and its `tier_runs` entry, whose `start` falls in the same second as that `latest` entry's `measured` time.
- Write them into `.scratch/test-cut-gate-report-figures.md` beside card 1's, with `internal/reportengine`'s `tier1` figures as none, since it holds no `tier1` test.
- When the run merged a parent commit that adds or removes tests in either package, name those tests beside the figures.
- Compare each package's test lines with its before figure: `internal/gatecli`'s are expected below it and `internal/reportengine`'s at or below it.
  When either is missed, ask the parent with `lym creel post --parent --expect-reply`, naming both figures.

`internal/gatecli`'s `tier1` processes after are expected at or under the before figure when no such merge happened; the change description states both whatever they show.

**ImpactSummary:** Test-only; two render tests lose fixed-text checks and one timing row folds into another; the scratch figures file gains the after figures.
