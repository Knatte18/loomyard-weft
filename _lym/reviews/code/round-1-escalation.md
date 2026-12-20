---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `landing-batch-keeps-place` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F5` (MEDIUM): Goal point 2 says a landing that moves main while runs wait never lands ahead of them. Other paths still land alone while live runs wait, and the change description names none: a landing that takes or drops a pull request (landsAtOnce, dropsBeamRecord), a failed-outcome run whose fixer change is not judged at the task head, and an othersQueued read failure. Fix: Two choices for the run's parent: accept these paths as exceptions to Goal point 2, recorded as a ruling, or build batching for each. The fixer adds a 'Remaining solo landings' line to _lym/landing/summary.md naming the three paths (mayLead at finalize_batch.go:112-118, decideLead at :244-249, othersQueued at finalize_queue.go:317-328) so the parent can rule.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A leader halted with HaltNoFailingRun loses its queue place: its no-outcome entry with a dead owner is pruned by the next holder, and its resume rejoins with JoinedAt now. So the Goal's first point, and the claim in doc.go, leadBatch's doc and the halt reason that each run keeps its place, do not hold for the leader. Fix: Keep the halted leader's place. Make the rejoin in joinQueue (finalize_queue.go:110-120) keep the JoinedAt of a standing entry of the same slug. Make the halt path keep that entry from Prune (landingqueue/queue.go:273-283), for example by recording on it, before landingHalt at finalize_batch.go:472 and :530, a state that Prune spares and the next Join clears. Unverified: which entry field can carry that state without breaking other readers of the queue record. If the parent rules that the leader may lose its place, correct the place claims instead: doc.go:122-123, the leadBatch doc at finalize_batch.go:400, the finalize_batchgate.go header line 3 and noFailingRunReason.
- `F2` (BLOCKING): Goal point 1 (a run holds its place until it lands or a test of its own fails) is not built for a run gating alone. When its landing gate or pre-verify fails with no failed run, such as on a farm refusal, the run still goes to its merge fixer, keepOutOfBatches gives it OutcomeFailed, and it leaves the queue's batches. The summary names this as the writer's own cut, and no entry or ruling backs it. Fix: In the single-run gate failure path, before runFixer and fixReview call keepOutOfBatches (finalize.go:1214 and :1298), and on the pre-verify failure that runs the fixer before the lock: when failedWithNoFailingRun(result) holds, halt with landingHalt(ctx, finalizeName, HaltNoFailingRun, ...) without setting an outcome and without spending a fixer attempt. Then drop the sentence starting 'A run landing alone whose own landing gate fails with no failed run is unchanged' from _lym/landing/summary.md. Unverified: the exact function where the lone gate's result is judged before runFixer, which the review did not read.
- `F3` (BLOCKING): Goal point 3 (Finalize never falls back to --host local for its landing gate) is built by no change. The gate's farm attempt still falls back to tier runs on this machine, and the summary says the change leaves that placement alone. The board entry's touches list internal/gatecli, and no entry or ruling drops the point. Fix: Make the Finalize landing gate and batch gate wait for the farm instead of falling back to this machine: run them farm-pinned (beamsetting.GateHostFarm, which execution.farmPinned and noLocalCandidate in gatecli/farmchoice.go:309-433 already treat as having no local candidate), or have the farm attempt's fallback (farmattempt.go:520-713) refuse the local run for the finalize gate key. Remove the summary's 'This change leaves that placement alone' design decision. Unverified: how the finalize gate call (gateslot Config.GateCall, used by loomcli/roundgate.go:40) carries a host, and what a hub with no farm peers should do; if building this is out of reach, the parent must record the drop.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add landing-batch-keeps-place --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule landing-batch-keeps-place --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue landing-batch-keeps-place --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept landing-batch-keeps-place` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept landing-batch-keeps-place` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue landing-batch-keeps-place` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
