Fixed: `TestSettleParent_UnrecordedLandingCommit/AnOlderRecordedLandingIsPushedWhileTheNewerRunIsStillLanding`.
The pass returned no error because a still-landing commit newer than every pushed tip is carried by no candidate, so nothing marked it as awaited.
`pushParent` in `internal/runpusher/parent.go` now awaits every still-landing blocker, so the pass is owed.

`lym gate test --gate darn-write` exits without a failure, and `lym loom lint-comments` is clean.
Nothing is left unfixed.
