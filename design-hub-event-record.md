# One rolling event record per hub in Bolt, written by every board write and every replay loss

`hub-event-record` · Task · feature, fabric, board, batten, dobby, report, cwd, testkit, pattern · draft

Decision record: [Sketch](decision-hub-event-record.md)

Depends on: [`dobby-intake-triage`](design-dobby-intake-triage.md), [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)

Filed from the Sketch `intake-under-full-autonomy`.

Takes: fabricengine's Bolt as the fabric-core chain leaves it (bolt.go's Commit, CommitWritten, Push, PushRecorded, Pull and PullThenCommitWritten, replay.go's ReplayOutcome, boltreplay.go's RegisterBoltReplayer); the board's write section (Board.boardCriticalSectionRollingBack in internal/boardengine/board.go) and its pusher start; lock.AcquireWriteLockWithin; intake-agent-guard's intake import and the existing intake close.
Delivers: D8 whole: internal/hubevents owning one JSON-lines file under Bolt's _lym named in internal/lymdirs, each line with UTC time, id, machine, actor, handle and slug, kind, what and why, unknown keys kept; an append under the board write lock its caller holds, or taken with a 5-second bounded wait, stamping time under the lock and committing the event file alone through a new fabricengine verb that commits a given path list under a held lock and takes none; git off under BOARD_SKIP_GIT; the Bolt pusher started; pruning past report.event_retention_days (internal/reportconfig/template.yaml, default 14, at least 1); a failed append logged, never failing its verb; the by-line-id BoltReplayer registered in cmd/lym beside the board's and in internal/testkit/boardkit; the PATTERN-hub-events line and hubevents in PATTERN-sole-parsers' background list. D9's first bullet: one event per committed board write in the write section, with actor and net change and the optional why payload key, intake imports with their outcome, and no event for SetRunStatus or writePushed writes. D9's replay-loss bullet whole with F22: Bolt.Push and PushRecorded return the lost and refused changes with their error across every retry's replay, and syncBoard, pushOwnerCommit, each boardengine caller of PullThenCommitWritten, pullBolt (internal/beamcli/dobbydeps.go) and pullBoltForCatchUp (internal/battencli/catchup.go) append one event per loss under a fresh lock, once per loss, before a failed push's error returns. D9's lym board intake close event with its reason.
Exports: hubevents' Append (actor, entry, kind, what, why) for a caller holding the board lock and for one that does not, and its span reader over the file, which hub-event-writers and hub-event-digest use.

The part changes these packages:

- internal/hubevents (about 550 changed lines)
- internal/fabricengine (about 250 changed lines)
- internal/boardengine (about 380 changed lines)
- internal/boardcli (about 60 changed lines)
- internal/beamcli (about 40 changed lines)
- internal/battencli (about 40 changed lines)
- internal/reportconfig (about 20 changed lines)
- internal/lymdirs (about 5 changed lines)
- cmd/lym (about 10 changed lines)
- internal/testkit/boardkit (about 5 changed lines)
- PATTERN.md (about 2 changed lines)
- pattern (about 40 changed lines)
