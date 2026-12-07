---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `nudge-reply-read-by-lym` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The board entry's case, a piecer that nudges an agent and then reads lym creel log for the reply, still holds for every stop the dobby does not nudge first. That covers the quiet run notice, which the change description defers to a follow-up note, and driver, arbiter, gate, verify and unsettled stalls. No Added after Discussion entry narrows the scope that way. Fix: The run's parent rules on one of two choices. (a) Accept the narrowing to idle and row-overrun chases, with quiet-notice-before-nudge as a follow-up board note. (b) Widen the step: either have the piecer's `nudge` verb (internal/dobbyengine/piecer.go, the piecerVerbs entry for ActionPiecerNudge) post through lym and wait a bound for the reply, printing it to the piecer, or bring the quiet run notice under nudgeFirst before offerPiecer in runNotice (internal/dobbyengine/runnotice.go). The fixer leaves the code as it stands until the parent rules.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The new settlement-table row nudge-await is missing from the overview's rendered autonomy table, which breaks PATTERN-autonomy-table and fails TestOverviewAutonomyTable_MatchesTheRenderer. Fix: In docs/overview.md, inside the autonomy table markers, insert the line `| nudge the agent holding an idle or overrun row through creel and read its reply, before a piecer or the orch takes the stall | none | none | lym |` directly after the row `| re-run a landing halted on transient failures only | none | none | lym |` (line 2400) and before the row `| start a cold piecer for a run notice or a chase in place of the orch's wake; ... |`. This follows the order in stopclass's actionOrder. Then run `lym gate test ./internal/orchengine` and confirm TestOverviewAutonomyTable_MatchesTheRenderer passes.
- `F2` (BLOCKING): The agent reading or answering the nudge is itself agent activity, so the nudged idle stall (or an unchased overrun stall, through atWorkRuns) reads gone and carryNudge records a lym-settle although the run never left its row visit. The later outcome line then claims the run moved and the agent had not replied. Fix: In carryNudge (internal/dobbyengine/nudge.go), stop treating the nudged stall's absence as its end. Set EndedAt and call recordNudgeSettle only when the child is still running at a different row visit (child.State == childStateRunning && stallPlace(child) != nudge.Place), and only while EndedAt and HandedAt are zero. When the child leaves the running state, as at a halt, drop the nudge with no settle event. While the child stays at nudge.Place, keep the nudge unchanged whether or not nudge.Stall is among this tick's stalls, so a slow stall that returns at the same visit reaches nudgeFirst with the nudge still pending. nudgeFirst then reads the reply and hands on once nudgeReplyWait has passed. The `stands` check goes. This one change also fixes three other cases. An idle and overrun pair at one visit can no longer settle falsely. A runNotices state-read failure, which empties quietRuns and unreadQuiet, no longer settles. The reply is no longer skipped once EndedAt is set. EndedAt can now only be set on a row change, which drops the nudge, so remove the `!nudge.EndedAt.IsZero()` cases from nudgeOutcome: ", which had not replied when its stall ended" and "; the run moved after the nudge and stalled again at the same row". Then remove the EndedAt field from NudgeState and sameNudge, and update the doc comments of carryNudge, NudgeState, the dobbyengine doc.go nudge section and the docs/overview.md paragraph to say a settle is recorded when the run leaves the row visit after the nudge. In TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall (internal/dobbyengine/piecer_test.go), change the `moves` row so that fresh activity alone records no settle and still hands on with the reply line. Add the settle case as a row in which the fake child's history length grows after the nudge, and assert the one batched settle there. The fake child reading that the harness exposes for HistoryLen is unverified: I did not read newKnockOffHarness.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add nudge-reply-read-by-lym --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule nudge-reply-read-by-lym --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue nudge-reply-read-by-lym --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept nudge-reply-read-by-lym` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/nudge-reply-read-by-lym/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/nudge-reply-read-by-lym/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/nudge-reply-read-by-lym/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/nudge-reply-read-by-lym/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/nudge-reply-read-by-lym`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add nudge-reply-read-by-lym --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/nudge-reply-read-by-lym`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept nudge-reply-read-by-lym` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue nudge-reply-read-by-lym` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/nudge-reply-read-by-lym`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
