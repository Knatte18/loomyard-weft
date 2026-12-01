# Card 6 — records-reads-rules

**Create:**
- `plan:internal/fabriccore#RecordsTagOrder` -> `func RecordsTagOrder(local []fabriclayout.RecordsTag, origin map[string]string, originTimes map[string]time.Time) []fabriclayout.RecordsTag`
- `plan:internal/fabriccore#OriginOnlyTags` -> `func OriginOnlyTags(local []fabriclayout.RecordsTag, origin map[string]string) []string`
- `plan:internal/fabriccore#UncommittedPath` -> `type UncommittedPath struct`
- `plan:internal/fabriccore#UncommittedPaths` -> `func UncommittedPaths(porcelain, treeDir string, skip []string) []UncommittedPath`
- `plan:internal/fabriccore#SetAsideTagName` -> `func SetAsideTagName(prefix, slug, sha string) string`
- `plan:internal/fabriccore#FirstParentPositions` -> `func FirstParentPositions(newestFirst []string) map[string]int`
- `plan:internal/fabriccore_test#TestRecordsReadRules` -> `func TestRecordsReadRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#SlugRecordsTags`
- `internal/fabricengine#uncommittedEntries`
- `internal/fabricengine#snapshotTag`
- `internal/fabricengine#AnchoredFileFirstParentHistory`
- `internal/fabricengine_test#TestSlugRecordsTags`
- `internal/fabricengine_test#TestCommittedAnchoredFile`
- `internal/fabricengine_test#TestTrailerCommits`
- `internal/fabricengine_test#TestRemove_Snapshot`
- `internal/fabricengine/doc.go`
- `internal/fabriccore/doc.go`

**Delete:**
- `internal/fabricengine#underAnyPathspec`

**Uses:**
- `internal/fabriclayout#RecordsTag`
- `internal/fabriclayout#ArchiveTagSHALen`

**Intent:**
The rules of reading another pair's records, of setting aside uncommitted paths and of first-parent positions move into a new `internal/fabriccore/recordsreads.go`.
The engine keeps every read, fetch and object write, and every exported function keeps its signature, so `internal/battencli`, `internal/loomcli`, `internal/pairteardown` and `internal/weavercli` are untouched.

- `OriginOnlyTags` names the tags origin holds that the records repository lacks, sorted by name; `SlugRecordsTags` fetches and reads only those, as today.
- `RecordsTagOrder` merges the local tags, marked on origin when origin lists them, with the origin-only tags at their committer times, and orders them by committer time, then by name.
- `UncommittedPaths` parses the `git status --porcelain -z` listing `uncommittedEntries` reads: it skips a record shorter than four bytes, skips the source record a rename or copy record is followed by, and leaves out a path equal to or under a skip entry, so `underAnyPathspec` goes into it.
  `uncommittedEntries` keeps the `Lstat` that tells a present file from a deleted one.
- `SetAsideTagName` names a set-aside tag `<prefix><slug>/<short sha>`, the short SHA `fabriclayout.ArchiveTagSHALen` long; `snapshotTag` keeps the tag lookup and creation.
- `FirstParentPositions` gives each commit of a newest-first first-parent list its position `len-1-index`; `AnchoredFileFirstParentHistory` is its one engine caller.
  `TrailerCommits` keeps card 1's body, since `fabriccore.TrailerCommitsOf` already computes each position as `len(commits)-1-index`.
The choice between a pair's local records tip and origin's in `pairRecordsTip`, and the reads of `RecordsBranchFile`, stay engine reads: each branch is a read whose answer is a git fact, and its refusals wrap `ErrRecordsTipUnreadable` as today.

Tests.
`TestRecordsReadRules` is a tier0 table in `internal/fabriccore`, adding about 0.1 seconds to one `tier0` run:
origin-only tags named and sorted; the merged order by time then name, with the on-origin marks;
the porcelain parse with a rename record, a deleted path, a path under a skip entry and a short record;
the tag name; and the positions of a three-commit list and of an empty one.
`TestSlugRecordsTags` drops its ordering assertions, which the core rows hold, and keeps its reads on a real origin: origin tags listed, a locally deleted tag listed from origin with nothing written, a set-aside tag not on origin, an unlistable origin naming `ls-remote`, the branch file read locally, from origin and absent, and the upstream setting.
`TestCommittedAnchoredFile` and `TestTrailerCommits` both read a file at a commit: `TestTrailerCommits` drops its `AnchoredFileAt` row, kept as one row in `TestCommittedAnchoredFile` over `AnchoredFileAt`, and `TestCommittedAnchoredFile` drops its history row, which `TestAnchoredFileFirstParentHistory` holds.
`TestRemove_Snapshot` keeps holding the set-aside commit and tag on a real pair, and now also asserts the snapshot's printed mutations, its `commit_created` and `tag_created` entries, unchanged from before the move (D4, D5).
`internal/fabriccore/doc.go` gains the paragraph of these rules and `internal/fabricengine/doc.go` names them where it describes the reads.

**ImpactSummary:** four engine functions shrink to reads around core calls with unchanged signatures, so their callers in four packages outside fabric are untouched; three engine tests lose rows held by the core table or by each other.

**Commit:** 6: fabric: move the records reads, set-aside and position rules into the core
