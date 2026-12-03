# Reply

## Fixed

- The reported comment wraps and over-long lines in `internal/fabriccore/handover.go`, `internal/fabriccore/landingreads.go`,
  `internal/fabricengine/remove.go`, `internal/fabricengine/snapshotread.go`, `internal/fabriclayout/verbresults.go`
  and `internal/pairteardown/doc.go` are rewritten as shorter sentences.
- Once tests ran, `TestRemoval/APairOnAColleaguesBranchAlsoArchivesAndDeletesItsOwnBranches`
  and `TestRemoval/AnOwnRecordsTipTheArchiveTookIsNotTaggedTwice` failed.
  Both expect the `record_commit` step,
  but their fake walk reported a made commit only for the line of the pair's own branch, not the colleague's.
  The two rows now report the commit under the colleague's branch.
  Their expected values are unchanged.
- `TestGofmt_ModuleFilesAreFormatted` failed on my edit of `internal/fabriccore/removal_test.go`; the file is formatted.

## Left

Nothing.

`lym gate test --gate darn-write` passes on the committed tree.
