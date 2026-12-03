---
round: 2
focus:
  - "internal/creelengine/slackpost.go openingSlug: for each opening line form the orch and lym send (`[operator] held <slug>:`, `split ready <slug>:`, `merge ready <slug>:`, `severe halt <slug>:` with and without a key), does the slack-post event name the bare slug without a colon, and do the test rows use the real colon forms?"
  - "internal/hubreconcile/events.go snapshotAnchors and walk.go reconcileWorktree: does a rewrite of a local override file under the anchor's `.lym/config` (configengine.LocalFile) record a config event, and does the restore path in failRestoringConfig behave as before?"
  - "internal/dobbyengine/severe.go chaseStall: when sendOrch returns ErrNoOrchStrand under full autonomy, is a chase event recorded, and does the stall still move on to its Slack post?"
  - "internal/hubevents/doc.go: does the sentence about config rewrites claim only what the writers in the diff do?"
---

Each entry names a site changed or open after round 1, for a fresh read of the diff.
