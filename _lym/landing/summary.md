# One settler per review stop; no mail reaches a writer during its gate

This fixes two races in which two agent sessions acted on the same piece of work at once.

## One settler per review stop

`lym loom circling accept` and `lym loom circling continue` checked no caller identity.
At an escalated Bouncer stop, the run's arbiter and the run's orch could therefore both settle the stop:
in one run a `--in-scope` ruling was recorded that the orch's own call had been refused for,
most likely by an arbiter that was still judging the stop while the orch settled it.

At a Bouncer row both verbs now admit one settler.
The run's arbiter holds the stop while its in-flight marker stands before its deadline;
the arbiter writes the marker when it spawns and removes it when its envelope is written.
While the arbiter holds the stop, a call from any other session, the operator's shell included, is refused,
and the refusal names the arbiter's attempt and deadline and says to wait for the arbiter's verdict or for that deadline to pass.
Once the hold has ended, a call from the run's arbiter strand is refused and tells it to hand the stop on.
The caller is the run's arbiter when `LYM_STRAND_NAME` names the run's arbiter strand,
which `lym loom decision add --by arbiter` already checks the same way; that check is now one shared function.
A Finalize halt is unchanged, since the arbiter never settles one.

## No mail into a writer while its gate runs

A Darn-Write writer asked its parent to record a decision, and the parent first replied with an acknowledgement.
Reading that reply released the writer's held turn end, so the row's gate ran and spawned a gate fixer in the writer's worktree.
The parent's later decision mail then woke the writer, which committed the fixer's unfinished edit under its own subject.

Shuttle now writes a gate hold file in the run directory while a gate entry's closure runs, and a gate fixer runs inside that closure.
The file names the evaluating process.
While it stands with a live process, `Runner.SessionIdle` reads the writer's session as not idle, naming the gate,
and `Runner.Send` refuses with `ErrSessionBusy` and types nothing.
Creel's delivery goes through both, so the writer's mail stays queued until the gate and its fixer have finished.
A gate hold whose process is gone holds nothing, and `Wait` removes any leftover file on entry.
The verified send reads the hold again after its idle wait and before it pastes, so a send that read no hold at its start is still refused once an entry has begun.
The conditioned send reads the hold too.
The run's own re-prompt and pending sends go out after the closure returns, so they are not held.

The orch role now says to record a decision with `lym loom decision add` first and reply after,
and never to send a reply that only promises a later one, since reading any reply releases the writer's held turn end.
It also says the circling verbs refuse the orch while the arbiter still holds a stop.

Closes #323

## Design decisions

- `accept` takes the same settler check as `continue`.
  An arbiter's accept and an orch's continue race on the same stop in the same way, so guarding `continue` alone would leave half the race open.
- The arbiter's hold ends at its marker's deadline even when the marker is left behind,
  so a crashed arbiter or driver never locks the orch out of the stop.
- The acknowledgement case is settled by the orch's instructions rather than by reading the reply's text:
  nothing in a reply tells a promise of a later message from a final answer.
  The gate hold covers the case the instructions miss, since any mail that arrives once the gate has started now waits for it.
- The writer's mail is held rather than its session stopped, since the same writer session is re-prompted with the gate's findings.

## To check by hand

- `internal/shuttleengine/run.go` `Runner.Send`: the gate hold check is check-then-act.
  The early check at the top of `Send` can read no hold, and a gate entry can begin before the paste.
  The check in `sendVerified` after the idle wait narrows that window, but a hold taken between that read and the paste is not covered.
  Confirm no gate closure sends to the writer through the verified path while its own hold stands.
- `internal/loomcli/circling.go` `circlingWayArbiterHolds`: the refusal assumes a driver will hand the stop on.
  Where an arbiter attempt is left with no driver, no hand-on comes and only the marker's deadline frees the stop.
  The refusal, `orch-role.md` and `role-autonomy.md` now say so; confirm the wording matches that case.

## Tests

- `TestCirclingVerb_Refusals` gains rows for another caller while the arbiter holds the stop, for `continue` and `accept`,
  for the arbiter once its hold has ended or its marker is past its deadline, for an unreadable marker,
  and for a geometry that does not read.
  `TestCirclingVerb_Records` gains a row for the arbiter ruling a finding in scope while it holds the stop,
  and one for another caller once the marker is past its deadline.
- `TestGate_HoldRefusesSendPastTheIdleWait` pins that a send reaching its paste while the hold stands is refused,
  and `TestGateHolds_ReadsOnlyALiveHolder` that only a hold naming a live process holds anything.
- `TestGate_HoldsWriterInputWhileEntryRuns` probes and sends to the writer from inside a gate closure,
  and checks that the probe reads busy naming the gate, that the send is refused with `ErrSessionBusy` with nothing typed,
  and that the hold file is gone after the entry.

## Merge danger

**Door:** two-way
**Blast radius:** runs
