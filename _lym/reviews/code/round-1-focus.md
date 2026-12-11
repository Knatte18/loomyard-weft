---
round: 1
focus:
  - "internal/fabriccore/boltrealign.go and boltrealign_test.go: does the verdict cover every D6 case (replay from twin, move when twin or folded day, squasher's own push entry, ordinary divergence, rollback, absent Bolt) and drop no local commit? Does the table test have a row for each acceptance case?"
  - "internal/fabricengine/boltrealign.go: does the engine read the full reflog via gitrepo.Repo.Reflog (not fabriccore.TrackingValues), pick the newest value the local head descends from, and re-judge under the board write lock and push lock so an already-realigned Bolt is left alone?"
  - "All three judges consult the verdict: boltpull.go (Bolt.Pull via bolt.go), JudgeBranch in originjudge.go/originreconcile.go, and retryBoltPush in pushclassified.go. Is any call site missed, and does every other case still reach BoltSkipDiverged unchanged?"
  - "internal/fabriccore/boltsquashday.go: does the effective-day step (UTC committer day, raised to predecessor's, capped at today, read oldest first) and the Lym-Bolt-Squash trailer read (date and baseline, baseline folding all days up to its own) match D2's rule, and do the tier0 rows pin the edge cases?"
  - "internal/gitrepo/firstparentreads.go: does the first-parent read return committer date and message correctly, and does it respect the gitrepo client boundary (cmd/lym/gitrepoboundary_test.go change)?"
  - "Replay change in internal/fabricengine/replay.go and fabriccore/replay.go: is the explicit base (last-held tip) and ended set limited to the commits after it, and are set-aside/restore behaviours on conflict unchanged?"
  - "Repository rules: PATTERN-fabric-core (no git or I/O in fabriccore), PATTERN-fabric-boundary, PATTERN-single-repo-hub (no spelling of refs/lym/), file-length cap on pushclassified.go, doc.go updates, and comment conventions in new files."
---

Seed focus for round 1, derived from the decision record's D6 and its acceptance criteria and the diff's file list.
