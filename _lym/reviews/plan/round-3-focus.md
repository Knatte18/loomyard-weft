---
round: 3
focus:
  - "`_lym/plan/06-replay-classification.md`, steps 5 and 6, against `replayBolt` and `replayWeft` in `internal/fabricengine/replay.go` and `runRule` in `internal/fabricengine/executor.go`: does every failure past `cherryPickOnto` that restores the Bolt starting tip today, failed reads included, still restore it, is each record such as `KindCommitsDropped` still written at the same point, is the baseline read for every Bolt replay that compares against it, and does the records replay gain a read that can fail a replay that landed?"
  - "`_lym/plan/07-pull-verdicts.md`, step 3, against `weftAnchorStopBeforePull` and its caller in `internal/fabricengine/pull.go`: does every path that stops today before `f.records.Fetch()` still stop without a fetch, is the own marker left unread past a standing move record, and does a named `TestPullFlow` row pin this?"
  - "`_lym/plan/11-reconcile-verdicts.md`, step 6, against `applyStaleRemoval`, `wireJunctionSet`, `wireScratchLink` and `scanOnDiskJunctionNames` in `internal/fabricengine/reconcile.go`: is the on-disk junction read made after the wiring and the scratch link, including for a pair whose anchored directory does not exist until wiring creates it, and are the skip notes the same as today's?"
  - "Every phased flow the plan's cards 5 to 9 and 11 describe, against the engine function each replaces: for each read, does it happen at the same point relative to actions, fetches and early returns as today, and does a failed read have the same consequence (restore, skip note, recorded mutation, error) given that `runRule` returns a read error that is no transport failure at once?"
---

Each entry asks whether a recast flow keeps today's read order and failure handling, which the decision record's D2, D3 and D5 bear on.
