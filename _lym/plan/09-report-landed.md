# Card 9 — report-landed

**Create:**
- `plan:internal/reportengine#LandedRun` -> `type LandedRun struct`
- `plan:internal/reportengine#ListLanded` -> `func ListLanded(src Sources) ([]LandedRun, error)`
- `plan:internal/reportengine#TreeReader` -> `type TreeReader interface`
- `plan:internal/reportengine#ExtractResult` -> `type ExtractResult struct`
- `plan:internal/reportengine#ExtractLanded` -> `func ExtractLanded(tree TreeReader, run LandedRun, dir, cwd string) (ExtractResult, error)`
- `plan:internal/reportcli#landedCommand` -> `func landedCommand() *cobra.Command`
- `plan:internal/reportengine#TestListLanded` -> `func TestListLanded(t *testing.T)`
- `plan:internal/reportengine#TestExtractLanded` -> `func TestExtractLanded(t *testing.T)`
- `plan:internal/reportcli#TestLandedVerb` -> `func TestLandedVerb(t *testing.T)`

**Edit:**
- `internal/reportcli#Command`
- `internal/reportengine#TestReadSegments_CodeSubdirAndItsArchivedGeneration`
- `internal/reportengine/doc.go`
- `internal/reportcli/doc.go`

**Extends:**
- `docs/overview.md`

**Uses:**
- `plan:internal/shedrun#ParseIndexRow`
- `plan:internal/shedrun#IndexRow`
- `plan:internal/shedrun#IndexRowRel`
- `plan:internal/shedrun#KeptDirRel`
- `plan:internal/gitrepo#TreeEntry`
- `plan:internal/gitrepo#Repo.TreeEntriesUnderDirAtRevision`
- `internal/reportengine#Open`
- `internal/reportengine#Compute`
- `internal/reportengine#Landing`
- `internal/reportengine#readLoomRecords`
- `internal/reportengine#noFinalizeReason`
- `internal/reportengine#world.tagWith`
- `internal/reportengine#newWorld`
- `internal/reportengine#RunRow.readSegments`
- `internal/reportcli#resolvePrime`
- `internal/reportcli#PrimeGeometry`
- `internal/reportcli#writeFile`
- `internal/reportcli#marshalStatus`
- `internal/reportcli#TestReportVerbs_RefuseOutsideThePrimeThenReportTheSeededRun`
- `internal/loomengine#DiscussionDirRel`
- `internal/loomengine#LoomReviewsDirRel`
- `internal/loomengine#LandingDirRel`
- `internal/planparser#PlanDirRel`
- `internal/driftengine#DirRel`
- `internal/fabriclayout#ArchiveTagSlug`

**Intent:** D6: `lym report landed` lists every archived run and extracts one run's kept records into a directory, read-only over the local records repository's archive tags.

Engine (`internal/reportengine`, a new `landed.go`):
- `LandedRun` holds the tag, its slug, the tag's commit and commit time, `Row *shedrun.IndexRow` (nil without an index row), `Derived bool`, `NotLanded bool` and `Reason string`, and a `Commit` and `Landed` time for a derived line.
- `ListLanded(src)` makes one `LandedRun` per tag of `src.Tags` that `fabriclayout.ArchiveTagSlug` names:
  - a tag whose tree holds `shedrun.IndexRowRel()` gets the row through `shedrun.ParseIndexRow`; a row that does not decode lists the tag with `Reason` naming the decode error and no row, and the listing goes on, since a kept tag never changes and an error would stop every later listing.
  - a tag without one runs `readLoomRecords`. A reason from it is the partial run's reason, and the run is `NotLanded` with it. With no reason, the run is derived only when its status history holds a Finalize entry with the outcome Done: it takes the commit and time of the landing `Compute(src, Options{FreshDays: 1})` joins to that tag (`Landing.Tag`). Without such an entry (a cancelled run whose Finalize is Stuck included) it is `NotLanded` with the reason that Finalize never ended Done.
  - order: a run with an index row before one without, then the tag's commit time newest first, then tag name.
- `TreeReader` is the read set the extract needs: `TreeEntriesUnderDirAtRevision` and `FileAtRevision`, which `*gitrepo.Repo` satisfies.
- `ExtractLanded(tree, run, dir, cwd)` writes the same fixed subtrees for every run, each where the tag holds it, at their `_lym/`-relative paths below dir: `loomengine.DiscussionDirRel()`, `planparser.PlanDirRel()`, `loomengine.LoomReviewsDirRel()`, `loomengine.LandingDirRel()`, `driftengine.DirRel()` and `shedrun.KeptDirRel()`, in slash form. `ExtractResult` lists the files written and the entries skipped. The write bound holds by four rules, each refusal naming its way forward and writing nothing:
  1. it writes regular and executable files only, and lists symlink and submodule entries as skipped, never creating them;
  2. it checks in this order, since the prime worktree a verb runs from is never empty: once dir is made absolute and cleaned, a dir equal to cwd or holding it is refused, way forward: pass a new directory or one outside the current directory; a dir that is a symlink or a non-directory (`os.Lstat`), way forward: pass a new or empty real directory; a dir that exists and is not empty, way forward: pass an empty or new directory; and a dir whose parent directory does not exist, way forward: pass a directory whose parent exists;
  3. (in the CLI, below) a `--tag` outside the slug's `archive/<slug>/` tags;
  4. it writes into the sibling `<dir>.extract`, made with `os.Mkdir`, which fails when the path exists; an existing sibling, a symlink included, is refused with a message naming the sibling's path, way forward: remove the sibling by that path. Once every file is written it removes an existing empty dir with `os.Remove`, which deletes only an empty directory, right before `os.Rename` of the sibling onto dir. Every failure removes the sibling; one before the rename leaves dir as it was, and a failed rename after the removal leaves dir absent, with an error saying so and the way forward: run the extract again, which then finds dir new. A killed process leaves the sibling for the operator, whom the next run's refusal names it to.
  It never fetches and never writes a ref.

CLI (`internal/reportcli`, a new `landed.go`): `landedCommand` builds `landed` with `--slug`, `--tag` and `--extract`, audience operator, prime only through `resolvePrime`, over `reportengine.Open(PrimeGeometry(location))`. It runs where the other report verbs run.
- With no flag it prints one line per run as JSON (`output.Ok` with a `runs` list): slug, tag, tip time, and the landing time and commit from the index row, or the row's reason, or `derived` with the joined commit and time, or `not landed` with the reason; and which kept records the run holds.
- `--slug` prints that slug's runs with their full index rows, in the order above.
- `--slug --extract <dir>` extracts the first run in that order, or the one `--tag` names.
- Refusals: `--extract` or `--tag` without `--slug`, way forward: pass `--slug <slug>`; a slug with no archive tag, way forward: `lym report landed` lists the slugs it has; a `--tag` not among `archive/<slug>/` tags of the slug, way forward: `lym report landed --slug <slug>` lists the run's tags. The extract's cwd is `lymcwd.CwdFrom(ctx)`; the tree reader is `gitrepo.New(geometry.RecordsRepo)`.
- Bound: it reads only the archive tags present in the local records repository and writes only under dir and its `.extract` sibling, besides removing an empty dir by rule 4. A run archived on another machine shows once the records repository has fetched its tag.
- `Command` registers it after `replies`, and both its doc comment's verb list and its `Long` name `landed`, which lists and extracts landed runs' kept records. The verb list opening `internal/reportengine/doc.go` adds `landed`, and the verb list opening `internal/reportcli/doc.go` adds `lym report landed [--slug <slug>] [--tag <tag>] [--extract <dir>]`, which lists archived runs and extracts one run's kept records. `docs/overview.md` adds `lym report landed` to the report verbs in the package tree line and the module list line.

Tests:
- `TestListLanded` (tier 0, rows over `newWorld` and `world.tagWith`). Rows:
  - a run with an index row and a full landed run without one are both listed, the second marked derived;
  - a cancelled run's tag, whose history holds a Stuck Finalize entry, is listed not landed with its reason;
  - two tags of one slug, the one with an index row first;
  - a partial run keeps its reason;
  - a tag whose index row does not decode is listed with that reason, and the other tags are still listed.
  Adds under 0.2 s.
- `TestExtractLanded` (tier 0, over a `TreeReader` fake in the test file whose entries and contents are literals, each row writing into a `t.TempDir()` path): a `FileAtRevision` that fails on the second file leaves no `.extract` sibling and dir as it was, absent and, in a second row, an existing empty dir (D6's part-way criterion). Adds under 0.05 s.
- `TestReadSegments_CodeSubdirAndItsArchivedGeneration` (tier 0) also puts kept copies (`_lym/kept/asks/asks.json`, a landing fixer report, the index row) in the tag, and asserts the same segments as without them (D1's convergence criterion). Adds under 0.05 s.
- `TestLandedVerb` (tier 1, `hubforge.CopyHub` and a real archive tag as `TestReportVerbs_RefuseOutsideThePrimeThenReportTheSeededRun` makes them, the tag tree holding a decision record, a review round, kept files and a symlink). Rows:
  - the listing;
  - `--slug`, a row-holding tag before one without;
  - `--extract` into a new dir writes the decision record, the review round and the kept directory at their `_lym/`-relative paths and reports the symlink skipped and uncreated;
  - `--tag` selects the other run, and a run without an index row extracts the same fixed subtrees;
  - an existing empty dir receives the run;
  - every refusal of D6 leaves no write and names its way forward: a non-empty dir, a symlink dir, a file dir, a slug with no tag, a foreign `--tag`, a leftover sibling (a symlink one included, its path in the message), the current directory, a directory holding it, and `--extract` without `--slug`.

**ImpactSummary:** One new verb registered in `Command`, one new engine file over the existing `Sources`, and one widened segments test; no existing report's output changes.

**Commit:** 9: Add lym report landed, which lists and extracts landed runs' kept records
