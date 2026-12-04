---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `autonomy-levels-rules` has stopped at round 1 and is `awaiting` a decision.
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

- `F12` (MEDIUM): Open risk for the parent: the entry says that at halts "the operator still decides releases and design"; D3 gives the orch at halts the run-level design calls (lym loom decision add, an agent's design question) as true does today Fix: The parent rules whether design at halts covers run-level design calls. If it does, the D3 rows "record a design choice with lym loom decision add" and "answer an agent's design question" become operator at halts; if not, the record keeps them orch and drops the Open risks line.
- `F13` (MEDIUM): Open risk for the parent: the entry asks that at full the orch builds every buildable note itself, never stopping to ask; D3 keeps a note that needs a Discussion, and so a motif task and a project, the operator's at full Fix: The parent rules whether the orch at full makes a motif task from a note that needs a Discussion. If yes, the D3 row "make a motif task or a project, or set profile wide" splits and its motif-task cell becomes orch at full; if no, the record keeps it and drops the Open risks line and the matching Rejected alternatives line.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D3's row "set a per-worktree config key or a task's run_settings" gives the orch this alone at halts with no stated bound, so an orch at halts can set beam.autonomy to full on its worktree or a task and take every full cell, and can flip the triage keys Fix: In D3, split the row: add a row "set beam.autonomy, in a worktree's beam.yaml or a task's run_settings" with operator at off, halts and full, and name the four triage keys of D6 in the same operator row or in a row of their own with the verdicts the writer picks. Then add a Bound line under D3 stating what the remaining config row lets the orch change alone (every other per-worktree key and run_settings key) and that no orch write raises a level. Extend the D3 acceptance criterion to check the new row's verdicts.
- `F2` (BLOCKING): D3's row "move a task in the start queue" gives the orch at full a permission it lacks today (contracts/orchrole/orch-role.md:42 allows a queue move only on the operator's word), contradicting D3's rationale that only the triage cadence changes what a level allows, and states no bound Fix: In D3, set the queue-move row to operator at off, halts and full, as orch-role.md:42 has it today. If the writer keeps orch at full instead, add a Bound line to D3 naming which tasks it may move (those whose parent_beam is the orch's own worktree) and what it may not skip, and change D3's rationale sentence "what a level allows changes only by the triage cadence of D6 to D9" to name this change too.
- `F3` (BLOCKING): D3's verdicts cannot drive the accept sites as D4 requires: the operator cell means "the operator may run the accept" at off but "refused" at full (circling.go:155 refuses only at full), and arbiterstop.RuleBudget, lym's arbiter and not the orch, must read the orch cell at halts as its own permission, so a site that only asks the table must still compare levels Fix: In D3, define the verdicts so each maps to one Go behaviour at every site: add a verdict for the full-level hold (for example `held`: no one accepts, the orch holds the run) and use it in place of operator at full in the rows "accept a review round over an open BLOCKING finding or a red gate" and "accept a review round past its spent budget"; and give the arbiter's budget accept a row of its own, verdict lym at halts and none at off and full, so RuleBudget asks that row. Update the sentence "An operator cell at full is no ask" and the D3 and D4 acceptance criteria to match.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add autonomy-levels-rules`.
The verbs that record the segment's outcome:

- `lym loom circling continue autonomy-levels-rules` for a round over the amended record
- `lym loom circling accept autonomy-levels-rules` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/autonomy-levels-rules/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/autonomy-levels-rules/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/autonomy-levels-rules/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/autonomy-levels-rules/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/autonomy-levels-rules`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add autonomy-levels-rules --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/autonomy-levels-rules`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept autonomy-levels-rules` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue autonomy-levels-rules` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/autonomy-levels-rules`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
