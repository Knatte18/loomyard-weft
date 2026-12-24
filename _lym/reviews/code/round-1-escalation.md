---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `peer-carried-farm-runs` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F5` (MEDIUM): The D13 criterion that a laptop serves a run with its swap file on, and that the server's memory.swap.current then reads 0, has not been run; the landing summary lists it as not run and no test reads that value under a real systemd unit Fix: Leave the code as it is. The run's parent chooses: have the operator serve one run on a laptop with swap on through the unit and record `/proc/swaps`, the server cgroup's `memory.swap.max` and its `memory.swap.current` afterwards, or accept the criterion as unproven until the first laptop deploy. A run's session may change no serve setting on a real machine, so neither this review nor the fixer can take the figure.
- `F10` (LOW): The root setup script still serves the removed forward: its sshd drop-in sets `AllowTcpForwarding remote`, and it records a boot id that nothing reads any more Fix: The run's parent chooses. Either keep both for now, since `restrict` on every key line already refuses a peer's forward, or remove them: set `AllowTcpForwarding no`, drop the `boot=` line and the `boot` value of the record (setup.go:373 and :379), drop `netdirs.BootIDFile`, update lymnet/peerengine/start_test.go:36, and raise `PeerSetupRevision`. Removing them has the operator run the root script again on each farm machine, and since the setting stands above the `Match` block it also stops the operator's own `ssh -R` through that sshd.

### BLOCKING findings of the round's review

none

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add peer-carried-farm-runs --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule peer-carried-farm-runs --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue peer-carried-farm-runs --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept peer-carried-farm-runs` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept peer-carried-farm-runs` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue peer-carried-farm-runs` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
