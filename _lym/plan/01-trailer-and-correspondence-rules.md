# Card 1 — trailer-and-correspondence-rules

**Create:**
- `plan:internal/fabriccore#ErrInvalidSnapshotTag` -> `type ErrInvalidSnapshotTag struct`
- `plan:internal/fabriccore#ErrInvalidSnapshotTag.Error` -> `func (e *ErrInvalidSnapshotTag) Error() string`
- `plan:internal/fabriccore#ValidateTrailer` -> `func ValidateTrailer(trailer fabriclayout.Trailer) error`
- `plan:internal/fabriccore#AppendSnapshotTrailers` -> `func AppendSnapshotTrailers(message string, tags []string) (string, error)`
- `plan:internal/fabriccore#AppendWarpSHATrailer` -> `func AppendWarpSHATrailer(message, warpSHA string) string`
- `plan:internal/fabriccore#AppendTrailerLine` -> `func AppendTrailerLine(message, key, value string) string`
- `plan:internal/fabriccore#TrailerValue` -> `func TrailerValue(message, key string) (value string, ok bool)`
- `plan:internal/fabriccore#ParseTrailerScanRecord` -> `func ParseTrailerScanRecord(record string) (weftSHA, warpSHA string, snapshotTags []string, ok bool)`
- `plan:internal/fabriccore#LoggedCommit` -> `type LoggedCommit struct`
- `plan:internal/fabriccore#TrailerCommitsOf` -> `func TrailerCommitsOf(commits []LoggedCommit, key string) []fabriclayout.TrailerCommit`
- `plan:internal/fabriccore#CorrespondenceEntry` -> `type CorrespondenceEntry struct`
- `plan:internal/fabriccore#ScannedTrailer` -> `type ScannedTrailer struct`
- `plan:internal/fabriccore#RebuiltCorrespondence` -> `func RebuiltCorrespondence(scanned []ScannedTrailer, seqs map[string]int) []CorrespondenceEntry`
- `plan:internal/fabriccore#ReachableAnchor` -> `func ReachableAnchor(entries []CorrespondenceEntry, reachable func(warpSHA string) (bool, error)) (CorrespondenceEntry, bool, error)`
- `plan:internal/fabriccore_test#TestTrailerRules` -> `func TestTrailerRules(t *testing.T)`
- `plan:internal/fabriccore_test#TestCorrespondenceRules` -> `func TestCorrespondenceRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#Fabric.commitWeftLocked`
- `internal/fabricengine#codeTipSettleSteps.runners`
- `internal/fabricengine#commitPendingRecords`
- `internal/fabricengine#messageWithTrailers`
- `internal/fabricengine#pullSteps.reanchor`
- `internal/fabricengine#pullSteps.readWarpAnchor`
- `internal/fabricengine#recordTrailerSHA`
- `internal/fabricengine#TaskCommitOf`
- `internal/fabricengine#CommitAnchoredPathsWithTrailers`
- `internal/fabricengine#CommitEmptyWithTrailers`
- `internal/fabricengine#Fabric.CommitWithTrailers`
- `internal/fabricengine#Fabric.scanWarpSHATrailers`
- `internal/fabricengine#Fabric.RebuildIndex`
- `internal/fabricengine#TrailerCommits`
- `internal/fabricengine_test#commitWeftTaggedWithDate`
- `internal/fabricengine_test#TestCommit_ResultFields`
- `internal/fabricengine_test#TestCommitWithTrailers`
- `internal/fabricengine_test#TestCommitEmptyWithTrailers`
- `internal/fabricengine_test#TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted`
- `internal/fabricengine/doc.go`
- `internal/fabriccore/doc.go`

**Delete:**
- `internal/fabricengine#snapshotTagPattern`
- `internal/fabricengine#ErrInvalidSnapshotTag`
- `internal/fabricengine#ErrInvalidSnapshotTag.Error`
- `internal/fabricengine#validateSnapshotTag`
- `internal/fabricengine#appendSnapshotTrailers`
- `internal/fabricengine#trailerLinePattern`
- `internal/fabricengine#appendWarpSHATrailer`
- `internal/fabricengine#endsInTrailerBlock`
- `internal/fabricengine#parseWarpSHATrailer`
- `internal/fabricengine#trailerKeyPattern`
- `internal/fabricengine#validateTrailer`
- `internal/fabricengine#appendTrailerLine`
- `internal/fabricengine#parseTrailerValue`
- `internal/fabricengine#parseTrailerScanRecord`
- `internal/fabricengine/anchor.go`
- `internal/fabricengine/anchor_test.go`
- `internal/fabricengine/trailer_test.go`
- `internal/fabricengine/index_test.go`
- `internal/fabricengine#AppendWarpSHATrailerForTest`
- `internal/fabricengine#AppendSnapshotTrailersForTest`
- `internal/fabricengine#ParseWarpSHATrailerForTest`

**Uses:**
- `internal/fabriclayout#Trailer`
- `internal/fabriclayout#TrailerCommit`

**Intent:**
The rules of the commit trailers and of the correspondence index move into `internal/fabriccore`, in a new `trailer.go` and a new `correspondence.go`.
They are pure functions over strings and lists, so the core holds them whole and the engine keeps only the git reads around them.

`trailer.go` takes, with today's behaviour and today's error text byte for byte:
`ErrInvalidSnapshotTag` (its message keeps the `fabricengine: invalid snapshot tag %q: must match %s` text, since D5 binds what a verb prints) and the tag charset it checks;
`ValidateTrailer`, today's `validateTrailer`, with its key charset;
`AppendSnapshotTrailers`, which validates every tag before appending any;
`AppendWarpSHATrailer` and `AppendTrailerLine`, which join a trailing trailer block or start one, through the one unexported block check that `endsInTrailerBlock` is today;
`TrailerValue`, which returns the last non-empty value of a key: `parseWarpSHATrailer` and `parseTrailerValue` are the same rule today, so both callers take this one function, `parseWarpSHATrailer`'s callers passing `fabriclayout.WarpSHATrailerKey`;
`ParseTrailerScanRecord`, today's `parseTrailerScanRecord`, which takes the unit separator `"\x1f"` as its own constant while `index.go` keeps the format string that writes it;
and `TrailerCommitsOf`, the selection `TrailerCommits` makes today: given the first-parent commits newest first as `LoggedCommit` values (SHA and message, in fabric's vocabulary since the core cannot take `gitrepo.LogCommit`), it returns each commit carrying key with its last value, its Warp-SHA value and its first-parent position `len(commits)-1-index`.

`correspondence.go` takes `CorrespondenceEntry` (warp SHA, weft SHA, warp sequence), `ScannedTrailer` (a weft commit's SHA and its Warp-SHA value, as the scan lists them newest first),
`RebuiltCorrespondence`, the dedup and order `RebuildIndex` makes today: walking oldest to newest the newest commit wins for a warp SHA, a warp SHA missing from seqs takes the sequence 0, and a stable sort by sequence keeps insertion order among equals,
and `ReachableAnchor`, today's `reachableAnchor` walk from newest to oldest that stops at the first reachable entry or the first predicate error; its predicate is the engine's ancestry read, so the walk still asks git once per entry it reaches and no more.
`index.go` keeps the git reads (`warpSeq`, the scan's `git log`) and converts between `corrEntry` and `CorrespondenceEntry` at the boundary; `corrindex.go` keeps the file-backed index.

The engine callers listed above call the core functions in place of the deleted helpers; `TaskCommitOf` stays an engine function, since `internal/reportengine` calls it, and its body calls `fabriccore.TrailerValue`.
`anchor.go` holds only `reachableAnchor`, so the file goes, and `pullSteps.readWarpAnchor` calls `fabriccore.ReachableAnchor` over its entries converted.
`handover.go`'s own `trailerValue` belongs to the merge and landing concern and is left as it stands.
`trailer.go`'s file header is reworded to the one function the file keeps, `TaskCommitOf`, with the trailer rules in `internal/fabriccore`'s `trailer.go`.

Tests.
`TestTrailerRules` is a tier0 table in `internal/fabriccore` (external package `fabriccore_test`) with a row per rule the deleted tests held:
append and parse round trip; a one-line subject is never a trailer block; a trailer joins an existing block; a message without the trailer parses as not found and the last of several wins;
snapshot tags appended in order, beside a Warp-SHA trailer, and an invalid tag (empty, newline, colon, space) refused with nothing appended and `*ErrInvalidSnapshotTag` matched by `errors.As`;
a trailer key outside the charset, a blank value and a value spanning lines refused with today's messages;
the scan record rows of `TestParseTrailerScanRecord` and of its multiple-tags test (no snapshot, one tag, several tags split on newline, a record with no Warp-SHA skipped, an empty record, surrounding newlines trimmed);
and `TrailerCommitsOf` over made-up commits: only carriers listed, newest first, positions, an empty value not counted.
`TestCorrespondenceRules` is a tier0 table with the rebuild rows (a warp SHA recorded twice keeps the newest commit, a missing sequence is 0, equal sequences keep insertion order)
and the walk rows of the deleted `anchor_test.go` (newest reachable, nearest older, none, empty input, a predicate error stops the walk and is returned).
Each table runs in well under a second; together they add about 0.1 seconds to one `tier0` run.

The engine tests that held these rules go: `trailer_test.go`, `index_test.go` and `anchor_test.go` whole.
`TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` stays, now matching `*fabriccore.ErrInvalidSnapshotTag` with `errors.As` and its doc comment naming `fabriccore.AppendSnapshotTrailers`:
it is the one engine test of a tags-only `Commit` refused before anything lands.
`TestCommitWithTrailers`' `AnInvalidTrailerCommitsNothing` row and `TestCommitEmptyWithTrailers`' `InvalidTrailerKeyIsRefused` row stay unchanged:
they alone reach `fabriccore.ValidateTrailer` through `Fabric.CommitWithTrailers` and `CommitEmptyWithTrailers`.
`TestCommitEmptyWithTrailers` now asserts the printed mutations of a landed commit, one `commit_created` entry at the weft with its SHA, unchanged from before the move (D4, D5); the trailer helpers change only how the message is composed, so this one assertion holds what they record.
`TestCommit_ResultFields` reads the warp message's trailer through `fabriccore.TrailerValue`, and `commitWeftTaggedWithDate` builds its message through `fabriccore.AppendWarpSHATrailer` and `fabriccore.AppendSnapshotTrailers`, so `AppendWarpSHATrailerForTest`, `AppendSnapshotTrailersForTest` and `ParseWarpSHATrailerForTest` go from `export_test.go`.
`internal/fabriccore/doc.go` gains a paragraph for the trailer and correspondence rules, and `internal/fabricengine/doc.go`'s trailer paragraph points at them.

**ImpactSummary:** fabricengine's trailer helpers and their callers in commit, pull, remove, code-tip settle and trailer commit paths switch to fabriccore; no caller outside fabric changes, and `TaskCommitOf` keeps its signature for `internal/reportengine`.

**Commit:** 1: fabric: move the trailer and correspondence rules into the core
