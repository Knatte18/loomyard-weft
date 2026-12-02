# Card 2 — landing-records

**Create:**
- `plan:internal/shedrun#LandingRecord` -> `type LandingRecord struct`
- `plan:internal/shedrun#ReadLandingRecord` -> `func ReadLandingRecord(keptDir string) (LandingRecord, bool, error)`
- `plan:internal/shedrun#WriteLandingRecord` -> `func WriteLandingRecord(keptDir string, rec LandingRecord) error`
- `plan:internal/shedrun#IndexRow` -> `type IndexRow struct`
- `plan:internal/shedrun#WriteIndexRow` -> `func WriteIndexRow(keptDir string, row IndexRow) error`
- `plan:internal/shedrun#ParseIndexRow` -> `func ParseIndexRow(data []byte) (IndexRow, error)`
- `plan:internal/shedrun#IndexRowRel` -> `func IndexRowRel() string`
- `plan:internal/shedrun#LandingRecordRel` -> `func LandingRecordRel() string`
- `plan:internal/shedrun#landingRecordFileName` -> `const landingRecordFileName = "landing.json"`
- `plan:internal/shedrun#indexRowFileName` -> `const indexRowFileName = "index-row.json"`
- `plan:internal/shedrun#TestLandingRecords` -> `func TestLandingRecords(t *testing.T)`

**Edit:**
- `internal/shedrun/doc.go`

**Uses:**
- `internal/shedrun#LandedSizeRecord`
- `internal/shedrun#WriteLandedSize`
- `plan:internal/shedrun#KeptDirRel`

**Intent:** D5's two records, their writers and their one reader, in `internal/shedrun` beside `LandedSizeRecord`, so `internal/landingshed` writes them and `internal/reportengine` reads them through one package.

- `LandingRecord` is the run's landing record, `landing.json` in the kept directory: `KeptTip string` (json `kept_tip`), the task branch's tip kept before the merge-ins, and `LandingCommit string` (json `landing_commit`, omitempty), the commit that landed the run on the parent branch. A `NoLanding string` (json `no_landing`, omitempty) holds why a settled record names no landing commit.
- `IndexRow` is the run's index row, `index-row.json` in the kept directory, json keys snake case: `Slug`, `Handle`, `Title`, `Recipe`, `ParentBranch`, `LandingCommit` (omitempty), `LandingTime` (RFC 3339 committer time of the landing commit, omitempty), `NoLanding` (the reason the row has no landing commit and time, omitempty), `PullRequestURL` (omitempty), `DriftVerdict` (omitempty), and `KeptRecords []string`, the `_lym/`-relative path of each kept record the run holds.
- `WriteLandingRecord` and `WriteIndexRow` write through `state.WriteJSON` under `lock.TrackedFileLockPath(path, ".lock")`, as `writeUsageRecord` does, so the write is atomic, its temp file is a `.tmp-*` sibling card 1's exclude line covers, and a rewrite keeps keys the type does not know (`PATTERN-tolerant-records`). A rewrite with the same values gives the same bytes.
- `ReadLandingRecord` reads through `state.ReadJSON`; found is false for an absent file.
- `ParseIndexRow` decodes an index row from bytes, the form a git tree read hands them, with `encoding/json` and no unknown-key refusal. It is the format's sole parser.
- `LandingRecordRel()` and `IndexRowRel()` are the tree-relative, slash-separated paths (`path.Join(KeptDirRel-in-slash-form, name)`), which a tag tree read and the index row's kept-records list use; the file names are the constants `landingRecordFileName` and `indexRowFileName`.
- The package doc's list of the records the package declares (`internal/shedrun/doc.go`) adds the landing record and the index row.

Test: `TestLandingRecords` (tier 0, table) pins a write then read of a landing record, a missing record reading as not found, `ParseIndexRow` over what `WriteIndexRow` wrote returning the same row, a second identical write leaving byte-identical bytes, and `ParseIndexRow` accepting a row carrying an unknown key (D5's tolerant-reader criterion), with each expected value a literal. Adds under 0.1 s to a tier0 run.

**ImpactSummary:** New types and functions in shedrun and one package doc line; no existing caller changes.

**Commit:** 2: Add the landing record and the index row to shedrun
