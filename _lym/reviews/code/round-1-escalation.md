---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `loomcli-broad-flow-tests` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (BLOCKING): Neither the done-when bar of halving the package's git calls per tier run nor the aim of a few broad flow tests is met; the change description's own figures give a cut of about a fifth. Fix: This needs the parent's ruling, since no fix the fixer can reach closes the bar. The bar is the record's done-when: git calls per tier run, as lym gate report gives them, at most half the base figure. The description's base figures are 7,763 (tier1) and 9,515 (tier2), so the targets are 3,881 and 4,757. Its reachable figure is 6,307 and 7,433, measured on 3ac949ca2. Top-level tier1/tier2 tests go from 40 to 31. The description names the three landing flows as the remaining cost, about 1,960 tier1 processes, almost all of them landing code rather than fixture setup. It also says no test in internal/landingshed or internal/runpusher covers those steps over a real hub. Choice A: accept the reachable cut of about a fifth and record the shortfall as a ruling. Choice B: keep the bar, which means giving up real-hub coverage of landing steps in TestFinalizeQueue_RunsLandOverOneHub, TestParentPush_HeldLandingsSettleWithTheirDoneWrites and TestLocalLanding_FlowOverOneHub, or moving it to tier0 rows in internal/landingshed and internal/runpusher. Unverified: the reviewer did not re-measure the per-flow figures.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Neither the done-when bar of halving the package's git calls per tier run nor the aim of a few broad flow tests is met; the change description's own figures give a cut of about a fifth. Fix: This needs the parent's ruling, since no fix the fixer can reach closes the bar. The bar is the record's done-when: git calls per tier run, as lym gate report gives them, at most half the base figure. The description's base figures are 7,763 (tier1) and 9,515 (tier2), so the targets are 3,881 and 4,757. Its reachable figure is 6,307 and 7,433, measured on 3ac949ca2. Top-level tier1/tier2 tests go from 40 to 31. The description names the three landing flows as the remaining cost, about 1,960 tier1 processes, almost all of them landing code rather than fixture setup. It also says no test in internal/landingshed or internal/runpusher covers those steps over a real hub. Choice A: accept the reachable cut of about a fifth and record the shortfall as a ruling. Choice B: keep the bar, which means giving up real-hub coverage of landing steps in TestFinalizeQueue_RunsLandOverOneHub, TestParentPush_HeldLandingsSettleWithTheirDoneWrites and TestLocalLanding_FlowOverOneHub, or moving it to tier0 rows in internal/landingshed and internal/runpusher. Unverified: the reviewer did not re-measure the per-flow figures.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add loomcli-broad-flow-tests --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule loomcli-broad-flow-tests --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue loomcli-broad-flow-tests --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept loomcli-broad-flow-tests` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/loomcli-broad-flow-tests/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/loomcli-broad-flow-tests/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/loomcli-broad-flow-tests/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/loomcli-broad-flow-tests/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/loomcli-broad-flow-tests`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/loomcli-broad-flow-tests`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept loomcli-broad-flow-tests` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue loomcli-broad-flow-tests` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/loomcli-broad-flow-tests`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
