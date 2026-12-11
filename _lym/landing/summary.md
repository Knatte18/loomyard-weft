# Release raddle-filed drafts when the board replay lifts their park

A park lift and a raddle filing made on different machines' boards meet only in the board replay (`FabricReplay.Apply` in `internal/boardengine/replay.go`).
The replay merged the park as a field and ran no release, so a part filed draft under that park stayed draft.
`offerDrafts` in `internal/autonomyengine/release.go` skips filed drafts, so nothing offered it until someone released it by hand.
The replay now releases such a part and stamps the release, as a direct write that lifts the park already does.

## What changes

- `Apply` calls the new `releaseReplayedRaddleParts` after it applies the commit's store files, so the raddle store it reads is the one the commit leaves.
- A part counts as parked before the replay when origin's entries or the commit's entries put it under a park.
  Each side is checked with `releaseUnparkedRaddleParts` against the board the replay leaves, so the filing and the lift may come from either machine.
- A park the commit adds counts as a standing park only when the commit's parent held it.
  A park added by the commit may not land (for example when the commit is refused whole), and then it lifts nothing.
- When the raddle store is unreadable and a lifted park covers such a part, the replay releases none and logs a warning.
  It does not fail the replay.
- A replay that releases a part counts as having applied something, so it saves `board.json` and re-renders the output files even when nothing else changed.
- `releaseUnparkedRaddleParts` now also skips a task that already carries a release stamp in the board after the write.
  Without this, running it a second time over the replayed board would stamp a part twice.
- The replay's doc comments in `internal/boardengine/doc.go` and on `Apply` now describe the release.
  The `releaseUnparkedRaddleParts` comment now says a candidate has no release stamp in either board.
  They replace the earlier text that accepted the gap, and name the release as the one exception to "the park and raddle store rules run only on a direct write".

## Design decisions

- The release runs inside the replay rather than as a later pass, so a park lift that meets a filing there releases the part at once.
  A part still stays draft when the raddle store is unreadable, when a beam-shape filing's project is no beam, or when another park the replay keeps holds it.
- The replay consults both origin's pre-replay entries and the commit's entries as the "before" board, because either side may hold the park.
  The commit side is cleared of parks its parent did not hold, so a park the commit introduces cannot trigger a release.
- Only the release is added to the replay.
  The park, task-creation and other raddle store rules still run only on a direct write.

## To check by hand

- `replay_test.go` adds three cases:
  a park lift made by the commit over a part origin filed, a part the commit filed under a park origin lifted, and a park the commit adds that does not land.
  The shared test setup now creates the parent directories of `originFiles`.
  I did not run the suite for this description.
- The park-release paragraph in `doc.go` and the `Apply` comment describe the replay as releasing a part whose park it leaves lifted;
  check that wording against the unreadable-store case, where it releases none.

## Merge danger

**Door:** two-way
**Blast radius:** board
