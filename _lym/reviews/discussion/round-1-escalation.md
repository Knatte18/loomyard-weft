---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `lym-peer-mesh` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row,
  or the fixer deferred a carried finding in this round and the round before, so another round would defer it again.
  The detail below, when present, names each such finding and the fixer's reason.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F14` (MEDIUM): Own-user mode, and with it the operator's ruling that OSL46 can serve, rests on OSL46 allowing unprivileged user namespaces with capabilities, which the record leaves unchecked; on Ubuntu since 23.10 kernel.apparmor_restrict_unprivileged_userns can also strip them, and the writer had no way to read OSL46's settings from Neve. Fix: For the run's parent: have the operator run `unshare --user --map-root-user --mount sh -c 'mount -t tmpfs none /mnt'` on OSL46 and record its exit status, with the values of kernel.unprivileged_userns_clone and kernel.apparmor_restrict_unprivileged_userns, as an added decision; or accept the gap that OSL46 may serve no peer and keep the Open risks line.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D6 farm-user mode shares one farm user among all peers, whose login is `restrict,port-forwarding` with no forced command (internal/gatecli/farmssh.go:298), so every approved peer runs any command as that user: it reads or rewrites other peers' hubs' code and results under /srv/lf, can register a pairing under another peer's name since a pairing names no machine or origin (internal/farmwire/pairing.go), and a revoked peer keeps all of this, not only the start script D1's Bound names. Fix: In D6 (and D1's Bound at line 46, D3's Bound at line 74, D4's Bound at line 88), decide how a farm-user server ties a login and a lease to one peer that the shared user cannot forge, and what bounds one peer from another's stores: either a forced command per peer key in the farm user's authorized_keys that starts only the server with that peer's identity, or one farm user per peer. State the chosen bound and what a revoked peer can still do until the setup script reruns. If the shared, unrestricted login stays, narrow D3's and D4's Bound claims to say a machine that any approved peer shares a farm user with can read the hub's code.
- `F2` (BLOCKING): D3's carry-over lets Septim run a hub's code with neither machine's D1 record naming the other, against the Goal (line 6), D1's live-link rule (line 31) and the declared PATTERN-gate-farm text; nothing ends it (revoke finds no record entry, serve off and the hub list do not reach it, it runs at the whole slot count, and Septim has no policy directory until its setup script reruns), and D1's sender rule would in fact keep the run off Septim, so the D1/D3/D4 criterion asks for both outcomes. Fix: Rewrite D3's carry-over to state: which record entries stand in for the missing approvals on the sender and on Septim (for example, the sender's first `lym peer` verb or the server's first policy read writes an entry from the farm-machine record); that `lym peer revoke`, `lym peer serve off` and the slot cap end or bound it; what a farm-user server does when no policy file exists; and what it matches the pairing's hub short name against, since D4 names hubs by origin. Then amend the Goal's line 6 and the declared PATTERN-gate-farm text to cover the carry-over, or make the carry-over a one-time operator approval so both still hold. Update the D1/D3/D4 acceptance criterion to pin that a revoke ends a carried-over link.
- `F3` (BLOCKING): D6 own-user mode runs a peer's run under the operator's uid and masks only the home directory, so every operator-owned file outside home (repositories under /srv or /data, /mnt/c on WSL) stays readable, mode 0600 included; D6's Bound that only world-readable files stay readable, as for a farm user's run, is false, and the D6 title fails. Fix: In D6, state how own-user mode hides operator-owned files outside the home directory: for example, a runner that maps the operator's uid to an unmapped id so owner bits no longer apply, or a mask set that covers every mount the operator can write, with the Windows-drive and interop probes kept or dropped by name. Rewrite D6's Bound (line 124) to name what stays readable under the chosen design.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add lym-peer-mesh`.
The verbs that record the segment's outcome:

- `lym loom circling continue lym-peer-mesh` for a round over the amended record
- `lym loom circling accept lym-peer-mesh` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/lym-peer-mesh/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/lym-peer-mesh/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/lym-peer-mesh/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/lym-peer-mesh/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/lym-peer-mesh`.

## What to do

Settle the question only when a recorded operator decision answers the envelope's question directly.
A recorded operator decision is one of:

- A passage of the task's board entry that the entry marks as an operator decision with a date, as `Operator decision (<date>)` does.
- A board note whose body states that it records an operator decision.
- A decision-record entry added with `--by operator` that is already in the committed decision record when the escalation arrives.
- A Discussion answer that the support log's `## Interview` shows the operator gave.

These never count: an `Idea` or agent-suggestion passage, an operator view not marked as a decision, a decision-record entry added with `--by arbiter` or `--by parent`, a writer's auto-pick, and an `## Auto-mode assumptions` entry.
`--by` is an unverified label, since only `--by arbiter` is restricted, so a `--by operator` entry counts only when it was in the committed decision record before the escalation.
Never settle a question whose answer widens the task's scope, and never accept over an open design-wrong finding unless a recorded operator decision covers that finding.
At cause `budget`, decide nothing: report back to your parent session what the cause names,
which the parent settles by accepting the round or ordering another one.

When a recorded operator decision answers the question:

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add lym-peer-mesh --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/lym-peer-mesh`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept lym-peer-mesh` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue lym-peer-mesh` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/lym-peer-mesh`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
