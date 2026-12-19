# Card 32 — beam-teardown-flow

**Create:**
- `plan:internal/beamcli#TestTeardownFlow` -> `func TestTeardownFlow(t *testing.T)`

**Delete:**
- `internal/beamcli#TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders`
- `internal/beamcli/ownerarchive_integration_test.go`

**Uses:**
- `internal/beamcli#tearDownLeftovers`
- `internal/beamcli#archiveOwnerTips`
- `internal/beamcli#ownerArchiveBeforeRefusal`
- `internal/beamcli#readHubWorkspace`
- `internal/beamcli#archiveOwnerTagsOnCodeOrigin`
- `internal/beamcli#rootHoldJSON`

**After:**
- `26-beam-rig`
- `27-beam-dobby-rules`

**Intent:**
Add `internal/beamcli`'s `tier1` teardown flow for leftover pairs and owner archives (D4).

`TestTeardownFlow` goes in `internal/beamcli/dobbyleftover_integration_test.go`, over one hub from the rig:
- leftover pairs: a landed, a cancelled and a halted review pair are torn down with their workspace folders through `tearDownLeftovers`, and a landed pair whose landing is owed stays with its reason;
- owner archives: `archiveOwnerTips` archives the worktree's own pair and the runs under it on the code origin; `ownerArchiveBeforeRefusal` archives nothing while an adopt this machine holds covers the worktree.
Each step asserts what the hub then holds: the pairs and folders gone or kept, the archive tags on the code origin, the dobby's kept-pair reason.
It keeps one wiring row of `leftoverRequest`, `landedPairReason` and `ownerArchiveSlug`, which card 27 moved.
`ownerarchive_integration_test.go` holds `TestArchiveOwnerTips_CoversTheWorktreesOwnPairAndTheRunsUnderIt` and `TestOwnerArchiveBeforeRefusal_SkipsWhileAnAdoptCoversTheWorktree`, both now steps here, and its helper went to the rig in card 26, so the file is deleted.
The flow stays `tier1`, the lowest tier a real hub runs in.

**ImpactSummary:** Test-only inside `internal/beamcli`'s `tier1` files: three tests fold into one flow and one file goes; no production file or other package changes.
