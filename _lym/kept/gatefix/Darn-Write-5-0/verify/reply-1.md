Fixed: `TestRealignVerdict/AnAbsentBoltWithCommitsPastTheWindowStaysDiverged` in `internal/fabriccore/boltrealign_test.go`.
The row expected no local commits, but `GatherRealignFacts` documents that it reads `Local` whenever a last-held tip is set and origin does not descend from it.
For head `L` past tip `T` that gives `[L]`, so the row's `wantLocal` is now `[]string{"L"}`.
The verdict and base assertions of the row are unchanged, and the fix is committed.

Not fixed: `cmd/lym TestGitrepoBoundary_PinnedRunCallSites` fails in the `lym gate test --gate darn-write` run.
It reports that `FirstParentChain` is runner-bound but not pinned.
The report does not list it, and my edit did not cause it: the method comes from the earlier commit `461d41595`.
Pinning it in `cmd/lym/gitrepoboundary_test.go` is a guard-list change that the card's author should decide.
