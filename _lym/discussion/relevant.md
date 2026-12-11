# Relevant files

- `internal/fabriccore/endedrun.go` `EndedSetNext`, `JudgeEndedAtTip`, `JudgeEndedInHistory` — the one rule that reads the board branch's history; its answer after a fold is a stated constraint
- `internal/fabricengine/replay.go` `readEndedSet`, `readEndedStep` — walks `board.json`'s history for the ended set
- `internal/fabricengine/boltreplay.go` `runLedger`, `RunLedger` — the Bolt replayers the realign replays local commits through
- `internal/boardengine/replay.go` `FabricReplay.File` — names `board.json` as the run ledger's file
- `internal/fabriccore/boltpull.go` `BoltPullRule` — the Bolt pull rule, one of the three judges that consult the realign verdict
- `internal/fabriccore/originjudge.go` `JudgeBranch` — the origin reconcile's branch verdict, which judges the Bolt too
- `internal/gitrepo/push.go` `ErrLeaseRejected`, `DeleteRemoteBranchLeased` — the leased remote operations the leased push joins
- `internal/boardengine/owners.go` `OwnedElsewhere` — the ownership read the dobby's trigger uses
- `internal/fabricengine/housekeeping.go` — owns store compaction; the reflog expiry joins it
- `internal/dobbyengine/cachetrim.go` — the dobby's existing daily job, beside which the trigger sits
- `internal/fabricengine/config.go` — declares `fabric` keys; the switch is added here
- `pattern/PATTERN-pair-remote.md` — Bolt and pair push rules and the archive-tag rule D9's note names
- `pattern/PATTERN-single-repo-hub.md` — the board ref in the one-repository layout and the namespace every push takes
- `pattern/PATTERN-gitrepo-client-boundary.md` — git through `gitexec` and `gitrepo`, and the remote-refs lock
- `pattern/PATTERN-owner-machine.md` — the root's owner and the catch-up from origin
- `pattern/PATTERN-fabric-boundary.md` — git on weft only in `fabricengine`, compaction only in `housekeeping.go`
