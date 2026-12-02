## Goal

One rolling event record per hub in Bolt, written by every board write and every replay loss

Takes: fabricengine's Bolt as the fabric-core chain leaves it (bolt.go's Commit, CommitWritten, Push, PushRecorded, Pull and PullThenCommitWritten, replay.go's ReplayOutcome, boltreplay.go's RegisterBoltReplayer); the board's write section (Board.boardCriticalSectionRollingBack in internal/boardengine/board.go) and its pusher start; lock.AcquireWriteLockWithin; intake-agent-guard's intake import and the existing intake close.
Delivers: D8 whole: internal/hubevents owning one JSON-lines file under Bolt's _lym named in internal/lymdirs, each line with UTC time, id, machine, actor, handle and slug, kind, what and why, unknown keys kept; an append under the board write lock its caller holds, or taken with a 5-second bounded wait, stamping time under the lock and committing the event file alone through a new fabricengine verb that commits a given path list under a held lock and takes none; git off under BOARD_SKIP_GIT; the Bolt pusher started; pruning past report.event_retention_days (internal/reportconfig/template.yaml, default 14, at least 1); a failed append logged, never failing its verb; the by-line-id BoltReplayer registered in cmd/lym beside the board's and in internal/testkit/boardkit; the PATTERN-hub-events line and hubevents in PATTERN-sole-parsers' background list. D9's first bullet: one event per committed board write in the write section, with actor and net change and the optional why payload key, intake imports with their outcome, and no event for SetRunStatus or writePushed writes. D9's replay-loss bullet whole with F22: Bolt.Push and PushRecorded return the lost and refused changes with their error across every retry's replay, and syncBoard, pushOwnerCommit, each boardengine caller of PullThenCommitWritten, pullBolt (internal/beamcli/dobbydeps.go) and pullBoltForCatchUp (internal/battencli/catchup.go) append one event per loss under a fresh lock, once per loss, before a failed push's error returns. D9's lym board intake close event with its reason.
Exports: hubevents' Append (actor, entry, kind, what, why) for a caller holding the board lock and for one that does not, and its span reader over the file, which hub-event-writers and hub-event-digest use.

## Scope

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

## Decisions

### D8 — One event record per hub, in Bolt

`internal/hubevents` (new) owns the hub's event record: one JSON-lines file under Bolt's `_lym` directory, named through `internal/lymdirs/dirs.go`.
Each line holds the time in UTC, a unique id, the machine, the actor, the entry's handle and slug when there is one, the event kind, what was done, and why.
The actor is the strand name, a lym program such as `<shortname>:DOBBY`, or `operator` for a call with no strand.
Reads keep unknown keys.

An append holds the board's write lock, the lock under which `commitDirty` in `internal/boardengine/sync.go` stages and commits Bolt's whole working tree,
and commits its own line before it releases that lock, staging the event file alone.
The board's write section appends under the lock it holds and commits the event file after its save and render.
Every other caller takes the lock with `lock.AcquireWriteLockWithin` (`internal/lock/lock.go`), waiting at most 5 seconds,
and commits in that bounded hold.
The commit goes through a new `fabricengine` Bolt verb that commits a given path list under a board write lock its caller already holds,
taking no lock of its own.
`Bolt.CommitWritten` is not used for it, since it takes the lock again on a new handle and would wait on its caller's own hold;
nor is `Bolt.Commit`, which stages the whole tree.
No event line stays uncommitted past the lock hold that wrote it, bar a failed commit, which logs and starts the Bolt pusher.
With git off, as `BOARD_SKIP_GIT` sets for the board, the line is written and nothing is committed.
The line's time is stamped under the lock, so a machine's lines stand in time order.
The append then starts the Bolt pusher board writes start, so the line reaches origin within the pusher's interval and no verb waits for a push.
An append that finds a line a day past `report.event_retention_days` (new key, hub-wide, default 14, at least 1) drops every line past the bound in the same write.
A failed append, such as a missing Bolt or the lock still held when the wait runs out, is logged and never fails the verb that made the event.

A Bolt replayer (`fabricengine.BoltReplayer`), registered wherever the board's replayer is, as heddle's is (`internal/heddleengine/replayer.go`),
merges a diverged commit by line id: origin's lines, plus the commit's added lines, less the lines the commit pruned, ordered by time then id.

Bound: the record holds what lym's verbs and programs report; a write made outside lym, such as a hand edit of `board.json`, makes no line.

Rationale: the operator ruled one file per hub, updated as events happen, pruned by age;
Bolt is the one place every machine of the hub sees, and the by-line replay keeps two machines' appends from conflicting.

### Added after Discussion (parent, 2026-12-02): F21: D6's held set closes the first-tick window and the outage gap, with a named gap bound

Decision: In D6: (1) the full-left time stored is the time of the last recorded tick that read the prime at `full`, set on the first tick that reads it below `full`, so a bug note created at or after that last full tick and before the full-since time is held; the notes filed between the last full tick and the dip's notice are held on purpose. (2) The gap rule runs on every tick that records, whatever the prime's level: when a tick comes more than the gap bound after the last recorded tick, every unseen bug note created since that tick goes into the held set, so a dobby restarted below `full` holds what was filed while it was down. (3) The gap bound is one named constant, twice dobbyengine's `idleCeiling`, in place of 'two tick intervals'. The D1-D6 acceptance bullet gains one row: a bug note under a beam at `full`, created while the dobby was down with the prime lowered to `true`, is held when the dobby restarts below `full` and the prime then returns to `full`.

Rationale: Round 3's F21 named the two remaining paths and the unnamed bound; its fix stays inside D6's held-set design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

### Added after Discussion (parent, 2026-12-02): F22: D9's replay losses are reported from a failed push and from the dobby's catch-up pull

Decision: In D9's replay-loss bullet: (1) fabric returns the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded` together with the push's error, accumulated over every replay the push's retries ran, and `syncBoard` and `pushOwnerCommit` append their events before they return a failed push's error as well as after a clean push; the plan writer picks whether the outcome rides in the return types or in the `Mutations` record the callers already pass. (2) `pullBoltForCatchUp` in internal/battencli/catchup.go is a fourth appender beside `pullBolt`, appending under a fresh board lock with D8's bounded wait after its pull returns. The pulls and pushes outside these four only log.

Rationale: Round 3's F22 named the two replays with no appender; its fix adds one carrier and one appender inside D9's design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

## Constraints

- A Bolt commit replays by entry only when a registered replayer claims every path in it (`internal/fabricengine/replay.go`), and every append commits the event file.
  So the event replayer is registered in every process that registers the board's, before any line is written.
  A build older than this change replays such a commit through the fallback it takes today for any unclaimed Bolt path.
- `report` is a hub-wide config module per `lym config --help`; `report.event_retention_days` lands with its default in `internal/reportconfig/template.yaml`, so no run writes hub-wide config.
  `beam.intake_interval_min` and `beam.triage_wait_h` land in `internal/dobbyengine/template.yaml`.
- Clocks of a hub's machines may differ; the record orders by each line's own time and does not correct skew.
- Event text, an intake close reason included, may quote an outsider's issue; the record and the digest are data for the operator, and no agent acts on them.
- `PATTERN-github-auth`: every GitHub read goes through githubclient, and only the intake verbs close an issue.

## Auto-mode assumptions

- Every default, placement and release rule in D3, D6, D7 and D8 is an auto-pick; the support log's Question ledger records each with its reason.

## Open risks

## Acceptance criteria

- D8: a tier0 hubevents test appends from two writers, one of them holding the board's write lock, prunes lines past the bound, keeps an unknown key,
  and replays a diverged commit onto origin's file by line id in time order.
- Review: `PATTERN.md` holds the `PATTERN-hub-events` line below.

## PATTERN changes

- `PATTERN-hub-events` — adds: Recording a hub event: only via `internal/hubevents` (new), into its one Bolt file under the board's write lock, from each verb's choke point and dobby; a failed write never fails its verb; lines merge by id on replay and drop past `report.event_retention_days`.
