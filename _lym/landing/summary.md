# Read archived runs in the reports of a hub anchored in a subdirectory

On a hub whose anchor is below its repository root, `lym report cost` left every run out,
`lym report timing` read 0 runs, and `lym report landed` marked every run "not landed" and extracted nothing.
The report engine read anchor-relative record paths, such as those of `TreeRunRels` and `UsageDirRel`,
as paths from the root of the archive tag's tree.

`fabricengine.AnchoredRecords` is a new read-only reader of the records repository that takes anchor-relative paths.
`reportengine.Open` now reads all records through it, so the fix covers every report over run records:
convergence, timing, cost, raddle, landed and fixers, and the cost view and retro that use the same snapshot.
Three other readers of archive tags had the same mistake and use the reader too:
`landed --extract`, the fixer tally of `lym gate report`, and `tools/tokencount`,
which reads each run's seed, status and change description.
The remaining readers already joined the anchor and are unchanged.

Design decisions:

- A path is placed under the anchor the revision itself records, so a tag made before a hub's anchor moved still reads.
  A revision that records no anchor uses the prime worktree's anchor.
  Its tree is not searched for one, since that would start a git process for each such revision.
- `tools/tokencount` with `-weft` knows no hub anchor, so there a revision that records none is read at its root.
- Reading the recorded anchor costs one git process per revision, kept for the rest of the command.
- A history walk limited to a path uses the anchor of the tip it starts from,
  so it finds no commit made under an earlier anchor.
- A revision whose recorded anchor is invalid fails the report with an error naming the revision.
- Paths in findings, kept records and extracts stay relative to the anchor (`_lym/...`), as on a hub anchored at the root.
- Line blame and pre-image reads moved from `Reader` to a new `CodeReader`, since only the code repository needs them.

Tests, with no new test function:

- The hub tests of `internal/reportcli` now all use a hub anchored in `backend`, so the package builds one hub template.
  `TestReportVerbs_RefuseOutsideThePrimeThenReportTheSeededRun` also checks the cost and landed reports,
  and `TestLandedVerb` covers the extract.
  The retro tests still open the same snapshot on a hub anchored at its root.
- The package's test cost baseline is stated as raised,
  for the anchor read per archive tag and the two added reports.
- `TestRunReadsArchivedShedStatus` of `tools/tokencount` reads one tag anchored at the root and one in a subdirectory.
- The fixer tally of `lym gate report` has no test of its own on a hub anchored in a subdirectory.

The study `docs/research/csharp-run-trial.md`, which found the fault, is marked as acted on.

## Merge danger

**Door:** two-way
**Blast radius:** reports
