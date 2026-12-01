```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens — for each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Behaviour → pinning test**

| Behaviour | Pinned by |
|---|---|
| Trailer append, value, snapshot tags, validation, scan record, carriers | `TestTrailerRules` |
| Invalid trailer refused by `CommitWithTrailers` / `CommitEmptyWithTrailers` | `AnInvalidTrailerCommitsNothing`, `InvalidTrailerKeyIsRefused` |
| Correspondence rebuild and reachable walk | `TestCorrespondenceRules` |
| Commit rule: phases, refusals, order, message, verdict | `TestCommitFlow` |
| Commit engine: phases, classification, Warp-SHA, mutations | `TestCommit_ResultFields` |
| Secret refusal; invalid tag | `TestCommit_SecretPath_RefusedAndCommitsNothing`; `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` |
| Partial commit, correspondence write | `commit_partial_integration_test.go` |
| Anchor marker words, holder choice, stop, segment, porcelain, move-record words | `TestAnchorRules` |
| `MoveInProgress` engine answers | `hubgeom/dobbygeom_test.go` (no record, free lock), `TestAnchorChange` (held and live) |
| `treeAnchor` committed-marker reads | `TestTreeAnchor` |
| `treeAnchor` fallback when nothing holds a wired name | **none** (finding 4) |
| Anchor change kind, landed, refusals, action order, undo | `TestAnchorChangeFlow` |
| Anchor move and integrate mutations, weft-lock failure, undo failure | `TestAnchorChange` |
| Failed `.lym` look in the apply and undo rules | **none** (finding 1) |
| Integration with no recorded tip, engine side | **none** (finding 2) |
| Records namespace, claim, layout words, one-URL refusals, probe verdict | `TestRecordsLayoutRules`, clone tests |
| Engine's choice of layout message | **none** (finding 3) |
| Records tag order, uncommitted paths, set-aside tag name, positions | `TestRecordsReadRules`, `TestSnapshotUncommitted` |
| `AnchoredFileAt` on an absent path | **none** (finding 5) |
| Import closure and above-fabric rules | `TestClosure`, `TestAboveFabric`, the two guards |
| Machine read through the installed codec | `TestOriginCodeTip_ReadsTheMachineThroughTheInstalledCodec` |
| Dropped add-spawns-pusher subtest | `AddSpawnsThePairPushAndReportsAFailedSpawnWithoutFailing` |

**Findings**

1. **MEDIUM, design.** `internal/fabriccore/anchorchange.go:162` and `:239`.
   - No test sets `LymErr`. This leaves untested both "a failed look lists the `.lym` move so running it reports the failure" and the undo's `lymBack` step on `LymErr`.
   - Deleting either `|| facts.LymErr != nil` clause fails nothing. A failed `Lstat` after an integration would then be silently swallowed.
   - Evidence: no `LymErr` in any `_test.go` (grep over `internal`); the rows are in `internal/fabriccore/anchorchange_test.go`.

2. **MEDIUM, design.** `internal/fabricengine/anchorchange.go:485-491`, `read` at `:521-531`.
   - No engine test resumes an integration record with an empty `U`. So the `FieldAnchorUpstream` read and the translation of a failed read or absent upstream into `Apply`'s cause never run on a repository.
   - If the cause translation broke, `undoError(nil, …)` would make `Apply` return `(false, nil)` after undoing, which reads as no failure. The core rows pin only the rule's undo list.
   - Evidence: the only `MoveKindIntegrate` use in `fabricengine`, `fabriccli` and `loomcli` tests is the record round-trip at `moverecord_test.go:27`.

3. **MEDIUM, design.** `internal/fabricengine/recordslayout_integration_test.go:122`.
   - `TestOriginNamespaceAt` was loosened with no `Loosened-Check:` trailer in the range. The `OriginRemoved` and `OnlyABranchMergeSettingLeft` rows now assert only `errors.Is(err, ErrRecordsLayout)`. The `FetchRefspecUnset`, `CodeFetchRefspec` and "default refspecs answers identity" rows are gone.
   - The core table holds the wording, but nothing holds that `originNamespaceAt` passes the right `originMissing` and claim to it. Inverting `originMissing` fails no test.
   - Evidence: `recordslayout_integration_test.go:96-127`, the diff of that file, and the trailers in `git log a9753bf02..HEAD`.

4. **MEDIUM, design.** `internal/fabricengine/anchormarker.go:117-119`, `treeanchor_integration_test.go`.
   - The `NoWiredNameAnswersTheFallback` row was removed and no test asserts that `treeAnchor` returns `fallback` when no directory holds a wired name. `TestAnchorRules` only asserts `found=false`.
   - The commit's `Loosened-Check: TestTreeAnchor` trailer admits this and gives no measured cause, which the rubric makes a finding.
   - Fix: restore the one row.

5. **LOW, design.** `internal/fabricengine/committedfile_integration_test.go:163`.
   - The `AnchoredFileAt` absent-path row (`found=false`) was removed with no successor. The only `AnchoredFileAt` test call left reads an existing file at an older commit.
   - The `Loosened-Check: TestTrailerCommits` trailer says only the older-commit row has a replacement and gives no measured cause.
   - Fix: add an absent-path assertion beside the older-commit one.

Outside my lens: plan card 6 says `TestSlugRecordsTags` drops its ordering assertions and `TestCommittedAnchoredFile` drops its history row, and the diff appears to do neither.

**Tool calls**
1. `git log` trailers, and a grep for `CommitWithTrailers` and invalid-trailer rows: commit messages and those tests were not in context.
2. Grep tests for `MoveInProgress`, `AnchoredFileAt`, layout error text and `TreeAnchorForTest`: needed to find successors of removed rows.
3. Grep for `MoveKindIntegrate`, `LymErr` and the pusher successor test: needed to find rows for the new branches.
4. Grep for partial-commit and correspondence tests, and read `AnInvalidTrailerCommitsNothing`: those tests were not in context.
5. Read `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart`: to check the named successor of the dropped subtest (no finding).
