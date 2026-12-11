---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `weft-history-squash` has stopped at round 1 and is `awaiting` a decision.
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

- `F9` (MEDIUM): The board entry says 'A force-push of weft is data risk; the design needs a Discussion with the operator.', and this Discussion ran autonomously while narrowing weft to the board branch and replacing 'never by hand' with a default-off switch the operator turns on; only the run's parent can settle whether this design goes on without the operator Fix: For the run's parent: choose to confirm the design with the operator before the run goes on, or accept the autonomous design behind the default-off fabric.bolt_squash switch, recording the call with lym loom decision add. Once that entry stands, the writer drops Open risks line 214's first bullet and closes Q11 in support-log.md.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D6 reads the last-held tip through the existing tracking-reflog read, which stops at the newest 'update by push' entry; on the machine that pushed the squash, D5 step 4's leased push writes that entry at the new tip S, so the read returns only S, the local head (the read tip T) does not descend from it, and D5 step 5's own realign falls to today's diverged path, local commit included Fix: In D6's first bullet, replace 'The existing tracking-reflog read in internal/fabricengine/originreconcile.go reads it' with a source that survives a push entry: for the Bolt, the verdict reads every value of the tracking ref's reflog (gitrepo.Repo.Reflog, not the truncation fabriccore.TrackingValues applies at gitrepo.PushReflogSubject) and takes the newest value the local head descends from, so the rewriter finds T, the fetch entry before its own push of S. State that evidence in the bullet: UpdateRemoteBranchLeased calls recordLandedPush, which moves the tracking ref with update-ref -m 'update by push' (internal/gitrepo/push.go:430, internal/gitrepo/pushdestination.go:146), and TrackingValues breaks at that subject (internal/fabriccore/rewrite.go:43). Add to the D6 tier0 verdict table a row 'the squashing machine's own realign after its push entry', and to the tier1 flow test's outcomes that the first clone ends level with origin's new tip.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add weft-history-squash`.
The verbs that record the segment's outcome:

- `lym loom circling continue weft-history-squash` for a round over the amended record
- `lym loom circling accept weft-history-squash` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/weft-history-squash/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/weft-history-squash/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/weft-history-squash/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/weft-history-squash/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/weft-history-squash`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add weft-history-squash --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/weft-history-squash`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept weft-history-squash` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue weft-history-squash` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/weft-history-squash`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
