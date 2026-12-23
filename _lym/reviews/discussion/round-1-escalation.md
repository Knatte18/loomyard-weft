---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `peer-one-opt-in` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F18` (MEDIUM): The record rests on an order the board does not hold: `machine-start-fa-followup-a9db22` changes verbs this design removes and stands unstarted, and this task's entry has no dependency on `farm-faults-are-infra-faults`, which the Notes say lands first. Fix: The run's parent decides two things. First, whether `machine-start-fa-followup-a9db22` is dropped, or runs before this work for its use until then: D2, D7 and D14 replace all it asks for. Second, whether the tasks split from this design depend on `farm-faults-are-infra-faults`, as D15 and the Notes assume. With the answers recorded, the second Open-risks bullet goes.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D3 takes a new key or a new name from the same node id without proof of the recorded key, so any process that can send from a listed node can take over that peer's entry, and D3's stated bound (only someone who can add a node) is false. Fix: In D3, replace the two bullets on a new key and a new name. State: a new name is taken only over a connection that proves the recorded key, and the D1 bindings follow it; a new key under a known name is never taken by itself, from the same node id or another, and `lym peer list` names it with `lym peer forget <machine>` as the way forward; a second name with a second key from one node id is a second peer, as two WSL distributions behind one Windows host are. Rewrite the Bound line: whoever can add an untagged node to the operator's tailnet user, and any process that can send from a node already listed there, can join as a new machine, but cannot take a known peer's entry. Repeat that second group in the first bullet's lead under Open risks. In the D3, D4 acceptance bullet, replace the refusal of a known name from another node with the refusal of a known name with an unproven new key, from the same node and from another.
- `F2` (BLOCKING): D15 says gate runs start again once both machines run the new build, but nothing restarts the peer service of the machine that signs the release, so its old process keeps a link that carries releases alone. Fix: Add to D7, beside the restart after an install: a peer service also restarts, under the same wait, when the installed `lym` is another build than the one it runs, whatever put it there. Add to D15: the first deploy of the new build restarts this machine's peer service itself, since the service then running is today's build, which restarts only after its own discovery installed a release; `tools/deploy` runs from the deployed checkout, so its new code does this at the first upgrade. Name the deploy tool's restart in the acceptance criteria for D15 as a Review bullet. Today `tools/deploy/release.go` `startListeners` replaces the farm listeners only, and `lymnet/lymrelease/decide.go` `Decide` installs nothing on a machine that signs with the trusted key. How the deploy restarts a service that runs outside its systemd unit is unverified.
- `F3` (BLOCKING): D7's swap back has nothing to put back: the operator's side keeps one release, which the install overwrites, the farm user's previous copy is unreadable to the operator, and the copy kept today lies on the sender, whose deploys D7 ends. Fix: In D7, after the swap-back sentence, state where the earlier release comes from: an install by the new build first keeps the release it replaces, with its manifest, signature, plugin tar and `lym`, beside the release directory, and the swap back sends that copy. State the first upgrade: today's build does that install and keeps no copy, so a farm whose server then fails is left without one, and `lym peer list` names the failed release and the peer setup script as the way forward, since that script installs the operator's `lym` for the farm user. In the D7 acceptance bullet, say that the swap-back case is a farm that has taken two releases of the new build.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add peer-one-opt-in`.
The verbs that record the segment's outcome:

- `lym loom circling continue peer-one-opt-in` for a round over the amended record
- `lym loom circling accept peer-one-opt-in` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept peer-one-opt-in` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue peer-one-opt-in` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/peer-one-opt-in`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
