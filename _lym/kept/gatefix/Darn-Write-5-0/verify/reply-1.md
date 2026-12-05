## Fixed

- `TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo`:
  `tagsOriginLacksByTree` in `internal/fabricengine/clone.go` fetches into FETCH_HEAD alone, as its doc says,
  but did not pass `--refmap=` and was not on the unlocked-fetch allowlist.
  The fetch now passes `--refmap=`, and the allowlist in `remoterefslock_test.go` gains `clone.go:tagsOriginLacksByTree`.
  This matches the existing `remoteleftover.go` entries.
  The gate no longer reports this test.
  Committed as `fix: tag-tree fetch passes --refmap= and joins the unlocked-fetch allowlist`.

## Left

- `TestEngineTests_StayWithinTheBuilderCallCap`: `internal/fabricengine`'s tests make 70 fixture builder calls against a cap of 64.
  The last commit's tag cases in `TestCloneHub_BuildsAHubFromItsOriginAndReplacesAStandingOne` (`broadreconcile_test.go`)
  added 6 `gitkit.Git` calls.
  The cap was already met exactly before that commit.
  Clearing it means raising the cap, which is a loosened limit,
  or moving the tag-tree rule into a table row in `internal/fabriccore`, which changes a card's scope.
  The fix needs a choice the record does not make, so I changed neither.
  Wrapping the calls in a local helper would hide them from the count, and I did not do that.
