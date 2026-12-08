# Landing queue: a run joining while a batch gate is young lands in it

A run that reached Finalize seconds after the parent lock's holder started its gate never joined that holder's batch.
It pre-verified its merge against the old parent tip with no lock held,
and once the holder landed and the parent moved, it took the lock and gated again on the new tip.
Two runs that arrived together so paid three full gates, where one shared gate would have landed both.

Now a batch leader watches its gate while the gate is young.
A run that joins the parent's landing queue in that window stops the gate,
and the leader takes its batch again with that run in it and gates the new chain once.
The joining run skips its own pre-verify while the holder's batch gates it or can still take it.

Closes #404

## What changes

- **Gate mark.** `internal/landingqueue` gains a `GateMark` record, one per parent branch beside the move mark,
  with `WriteGateMark`, `ReadGateMark` and `RemoveGateMark`.
  It names the leader and its process, the slugs of the runs the gate judges,
  and `TakesUntil`, the time up to which the leader stops its gate for a joining run.
  A mark whose leader's process is dead reads as none.
  The file is `gate.mark`, without the `.json` record suffix, so no entry listing of any version reads it as an entry.
- **New key `landing.batch_restart_min`**, default 3 in `internal/landingshed/template.yaml`.
  It is the window after a gate starts in which a joining run stops it; 0 turns the behaviour off, and a value below 0 reads as 0.
- **Leader side**, in the new `internal/landingshed/finalize_join.go`.
  The batch-leading block of `landUnderLock` moves into `leadQueued`, which loops: take the batch, gate, and take it again when a run joined.
  `gateWatched` wraps the chain gate in `gateChainCommit` and the lone-run gate in `checkGate`.
  It writes the mark, polls the queue every five seconds until `TakesUntil` and once at that time,
  and cancels the gate's context for the first live entry with no outcome that is not already a member.
- **Joining side.** `preVerify` asks `leftToLeader` before it gates with no lock held,
  and skips the pre-verify when the holder's mark names the run or its `TakesUntil` is still ahead.

## Design decisions

- Only the first gate after each take of the batch is watched, and only while the batch is below `landing.batch_max`.
  A bisection or a re-gate after a merge-in-required retry is never stopped.
- A run a gate was stopped for once never stops another gate of the same locked pass, so a run the rebuilt batch does not take cannot loop the leader.
- A stop counts only when the gate returned an error.
  A gate that finished on its own as the joiner arrived keeps its verdict, and is judged like any other gate.
- A cancelled gate yields no verdict: neither the fixer nor bisection runs, and the stopped chain is never landed.
- A lone leader first rewrites its own queue entry to its current task head.
  The merge of the parent under the lock moves that head past the one the entry joined with, and a batch lands a run only at the head its entry names.
  When that read or write fails, the gate is marked with no take window, so a joining run gates on its own as before.
- The issue's fallback, pre-gating a waiting run on the holder's head rather than the old parent tip, is not done.
  A run that arrives after the window closes still pre-verifies against the parent tip as before.
- Failures to write or remove the mark, or to read the queue, are logged and stop no gate.

The batch-leading block moved out of `internal/landingshed/finalize.go`, so its line ratchet in `cmd/lym/filelength_test.go` drops from 1716 to 1712.
`contracts/orchrole/role-landing-halts.md`, `docs/overview.md`, `pattern/PATTERN-landing.md`, `pattern/PATTERN-daemon-wakeups.md`,
`pattern/PATTERN-lym-files.md` and the `internal/lymdirs` and `internal/landingqueue` package docs describe the gate mark and the new behaviour.

## To check by hand

- A joining run that skipped its pre-verify because the holder's window was open,
  but that the rebuilt batch then does not take (for example because its task head moved since it joined),
  gates alone under the lock once the holder releases it.
  Before the change such a run paid a pre-verify with no lock and then a second gate under the lock once the parent moved;
  it now pays the locked gate alone, but that gate no longer overlaps the holder's.
- The tests cancel a shell-step gate.
  Confirm on a real hub that a `finalize` gate cancelled mid-run releases its gate slot and leaves the leader's worktree back on its task branch,
  and that the stop is logged with the joining run's slug.
- Confirm the window fits real arrival patterns.
  The window runs from the start of the leader's gate, after its batch wait and its merge under the lock, and closes once the batch is full.
  A second run that joins the queue within `landing.batch_restart_min` of that start should land with the leader through one completed gate.

## Merge danger

**Door:** two-way
**Blast radius:** landing
