---
round: 1
cause: decision
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `pipelined-chain-planning` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F21` (MEDIUM): The board entry's Bounds end with a bare 'Not for now (operator, 2026-11-28)', and no Decision for pipelined-chain-planning note or added entry settles it; the record reads it as the reason the entry runs motif, but it may cut a bound or part, and if it means the whole plan-ahead is not for now the task's purpose is in doubt Fix: For the parent: confirm the record's reading (the bullet marks the entry as motif-only and cuts nothing), or name what the bullet cuts. Once answered, the writer drops the Open risks line and changes any Decision the answer cuts.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D5 step 4 re-captures the drift baseline through driftengine's main capture at Dependency-Await, but CheckMainCapture refuses a main capture at any row other than Drift-Baseline or a blocked Drift-Await, and whenever HEAD is not the pair's merge base; D3's Drift-Baseline after Ahead-Await's merge meets the same HEAD check, and the record neither changes the precondition nor pins whether the merge fast-forwards Fix: In D5 step 4, state the change the re-capture needs and pin it: CheckMainCapture (internal/driftengine/checkmain.go) admits a main capture at a DependencyAwait row, and compares HEAD with the merged tip the merge record names instead of pairMergeBase (internal/loomcli/driftwiring.go) once a plan-ahead record is marked merged or being merged. Do the same for D3's path into Drift-Baseline, or record as a pinned fact, with the test or command output it rests on, that the merge of the parent into B's commit-free code branch fast-forwards, so that HEAD equals the merge base. Unverified: whether Parent-Align's merge fast-forwards; no merge argument was found in internal/fabricengine or internal/landingshed. Add a Constraint fact citing internal/driftengine/checkmain.go for the precondition, and a D5 criterion that the re-capture at Dependency-Await passes and that Drift-Await then finds the capture's head equal to HEAD.
- `F2` (BLOCKING): D6 states no runfsm.Act answer for Parked and no place for it in the state order beyond 'above running', so a new state falls to AnswerAct; hand verbs (lym batten run, lym loom resume, goto) then act on a parked run and reopen its session, while the dobby's own resume cannot reach D5 step 3, since the mark that only step 3 clears keeps the run judged Parked and skipped by pass planning Fix: In D6's park-mark bullets, state: the place of Parked in runfsm's order (below Landed, Cancelled, Cancelling and Paused, above Halted, Landing and Running, or the order the writer picks, with the reason); Act's answer for Parked (a wait with a new Reason and a refusal naming its way forward, the dobby's resume or a goto), and which verbs set it aside through runfsm.Aside; and how the dobby's resume reaches the row: either the resume pass sets Parked aside, or the dobby clears the park mark in a committed transition before it reopens the session, so the run reads Running when its pass starts. Add a Tier0 criterion in internal/runfsm for the order and the act answer, and a criterion that a hand lym batten run on a parked run with a pending dependency is refused with its way forward.
- `F3` (BLOCKING): D6's bound says the parent can move a parked run by goto or cancel, but only D5 step 3 clears the park mark and only once nothing is pending; a goto from Dependency-Await or Ahead-Await to Plan-Write or Ahead-Check leaves the committed mark, so the run is judged Parked at its new row and never driven; D2's goto back to Ahead-Check with every dependency landed writes no record and never says it removes the old record, whose unmerged state keeps D4's exemption on and sends D5 through its merge again Fix: In D6, add a bullet naming every path that clears the park mark: a goto out of a DependencyAwait row, a cancel and a discard (with D9's ahead_of clear), and Ahead-Check's own entry, which removes the old plan-ahead record whole before it writes a new one or none. In D2's Bound, replace 'A goto back to Ahead-Check takes a fresh snapshot and a fresh verdict and rewrites the mark' with that removal, and state that a goto to Ahead-Check after Webster has committed code is refused or not offered, since D5 step 4 rests on B holding no code change. Add D2 and D6 criteria: a goto from a parked Dependency-Await to Plan-Write leaves the run judged Running with no park mark, and Ahead-Check after a goto with every dependency landed leaves no plan-ahead record.
- `F4` (BLOCKING): D5 marks the record merged only at step 7, after D7 has recorded its entries, so a re-entry after a crash or halt between steps 3 and 7 merges, re-captures the baseline, gates, spawns the fixer and records every proposed entry again through lym loom decision add, which appends with no dedup Fix: In D5, add progress marks to the plan-ahead record, each committed with the step it follows: the merged tip after step 3 and 'realigned' with the recorded entry titles in the same commit as D7's decision add. On re-entry the row skips each step whose mark is set: no second merge when the merged tip is recorded, no fixer and no recording when 'realigned' is set. State that step 4's capture is re-run only when no passed capture on the merged tip exists. Add a D5 Tier1 criterion: a Dependency-Await re-entered after D7 recorded its entries records none again and goes on to step 7.
- `F5` (BLOCKING): Neither way forward of D7's over-cap Stuck lets the row pass: after recording the calls by hand, the resume re-enters D5 at step 3, re-runs the fixer and is Stuck over the same cap again; a goto to Plan-Write runs with D4's exemption still on, since step 7 never marked the record merged; this breaks PATTERN-refusal-way-forward's rule that a refusal names a way forward that works Fix: In D7, state that the over-cap Stuck first records the fixer's report as 'realigned' with no entries (F4's mark) and marks the plan-ahead record merged with the aligned tip set (D5 step 7), so a resume after hand-recorded entries goes straight to step 8's routing, and a goto to Plan-Write plans with the exemption off. Name that way forward in the Stuck's text: record the calls with lym loom decision add --amends-plan, then lym loom resume, or lym loom goto --to Plan-Write. Extend the D7 criterion so that after a hand-recorded amending entry the resumed row routes to Plan-Burler-Review without spawning a fixer.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which only the parent accepts. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add pipelined-chain-planning`, then record the segment's outcome with exactly one of:

- `lym loom circling continue pipelined-chain-planning` for a round over the amended record
- `lym loom circling accept pipelined-chain-planning` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/pipelined-chain-planning/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/pipelined-chain-planning/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/pipelined-chain-planning/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/pipelined-chain-planning/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/pipelined-chain-planning`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add pipelined-chain-planning --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/pipelined-chain-planning`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept pipelined-chain-planning` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue pipelined-chain-planning` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/pipelined-chain-planning`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
