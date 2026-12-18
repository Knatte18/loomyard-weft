# Split the run relay out of the autonomy module

The autonomy module did two jobs: it relayed runs' posts to the orch at every level, and it offered releasable drafts.
This splits them, so relaying stays always on and full autonomy's board work can grow in a module that runs only at `full`.
It also puts a step only the operator can take on the board, so it does not depend on the orch passing it on.

## What changes

**Run relay** (`internal/relayengine`, new; `PATTERN-run-relay`).
It runs in every dobby at every level and signs `<shortname>:RELAY` or `<shortname>:<slug>:RELAY`.
It takes over the old module's forwarding, answerer, operator hold, stale-halt drop and held-turn batching.
`internal/orchroute` and creel's parent fallback now follow its tick record, and its forwards open `[relay]`.

**Autonomy module** (`internal/autonomyengine`, rebuilt).
It runs only while the dobby's worktree reads `full`, checked each tick.
It acts only through `lym` child processes and its own creel mail, and a test pins its import set.
Its one step so far is offering releasable drafts.
Release planning moves to `internal/boardengine`, behind `lym board release-offers`.
Triage, intake and tidy lines still reach the orch through the run relay.

**Operator-only steps.**
On a halt of class `operator-step` the relay holds the run with the step as the reason
and files one `user` note naming the commands.
The halt's Slack knock-off now also names the command that closes that note.
The board refuses the relay every other write.

**Role, glossary and pattern text** names the two senders.
The orch role also says to relay an item an instruction puts to the operator at `full` as one keyless knock-off,
and that lym reminds only about knock-offs about a run.

## Behaviour to know about

- A worktree that reads `halts` now sends no draft offers,
  even for an entry whose own project chain sets `full`.
- On its first tick the relay moves the old `autonomy/` relay record to `relay/` and deletes the old tick record.
  Standing and waiting draft offers go to the module's cache, so none is offered twice.
  A draft changed between the old module's last tick and the first new read is not offered again until its next change.
  At `halts` that first read waits until the module runs.
- While taken-over entries stand, the relay also keeps reading and answering as `AUTONOMY`.
- A taken-over hold on an escalated round that was still owed goes to the orch as one line instead.

## To check by hand

- Four entries in `PATTERN.md` are shortened to make room for the new one:
  `PATTERN-code-conventions`, `PATTERN-fabric-core`, `PATTERN-run-fsm` and `PATTERN-hub-events`.
  Check that each dropped clause is still stated in its background file.
- The `lym` children that `runLymVerbAs` (`internal/beamcli/lymchild.go`) starts are waited on with a time limit
  but not registered in `internal/runproc`.
- The operator-step halt across dobby and relay (`internal/dobbyengine/knockoff_relay_test.go`)
  is tested only over a fake board and creel, so no real board write or Slack post is exercised there.
- A user note could be lost when the run's status does not give the halt (`internal/relayengine/held.go`).
  `held_test.go` covers a failed read;
  check by reading the code the case of a status that is unwritten or stands at another halt.
- The takeover could skip the old `AUTONOMY` mailbox when no old relay record exists
  (`internal/relayengine/takeover.go`).
  `TestRelay_TakesOverTheOldModulesRecordAndMailbox` covers that case, so only `markTakenOver` is left to read.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
