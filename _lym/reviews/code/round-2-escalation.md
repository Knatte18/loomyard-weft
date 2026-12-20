---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `landing-batch-keeps-place` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F13` (BLOCKING): After chainGateReruns reruns, the leader halts. Its loop process ends (looplock.go's selfLockOwner names the loop process as the entry's owner). The next lock holder's takeBatch (finalize_batch.go:129) then skips the held entry because its owner is not Live. That holder gates a new chain without the halted run and lands ahead of it once the farm takes runs again. The resumed run must then merge and gate again. So the batch and its gate mark are not kept across an outage longer than the bounded waits, which Goal points 1 and 2 ask for. Several claims say each run keeps its place: summary.md:46 (the bound costs no run its place), summary.md:22, doc.go:124-125, the finalize_batchgate.go header and noFailingRunReason. They hold only for the join time. Fix: Two choices for the run's parent. (a) Build the Goal's way: in the rerun loop at finalize_batch.go:458, drop the chainGateReruns cap for batchGateNoFailingRun. Keep gating the same chain under the batch's gate mark, waiting chainGateRerunWait (with a backoff) through fz.deps.Gather.Sleep before each call, until a call judges code or ctx ends. Do the same for a lone gate under the lock in gateStop (finalize_batchgate.go:102). This holds the parent lock through the outage, which the summary's design decision chose to avoid. (b) Accept the bound and keep the code. The fixer then rewords the place claims to say that a halted run keeps its join time, but that a live lock holder may land ahead of it while it is halted. Those claims are _lym/landing/summary.md:22-23 and :46, internal/landingshed/doc.go:124-125, the finalize_batchgate.go header line 3, the noFailingRunReason text (each keeps its place in the landing queue) and landingqueue/doc.go (and so its place).

### BLOCKING findings of the round's review

- `F12` (BLOCKING): The F2 fix halts a pre-verify, too, when its gate fails with no failed run. preVerify (finalize_preverify.go:56) runs gateAndFix with no lock held while another run holds the parent lock, and gateStop halts that call with HaltNoFailingRun. The run's loop process then ends, so the holder's later takes skip its held entry: takeBatch at finalize_batch.go:129 drops an entry whose owner is not Live. During a farm outage, every run that reaches Finalize behind a lock holder now halts. Before, it could have waited for the lock and been gated in a batch. Goal point 1 says a run holds its place until it lands or a test of its own fails, and a pre-verify is an optional early gate whose failure judged no code. Fix: In gateStop (finalize_batchgate.go:102-112), split the no-failing-run case on fz.lockHeld. landedWhilePreVerifying at finalize_preverify.go:81 uses the same test to tell the lock-free pre-verify from a locked gate. Keep the halt when the lock is held. When it is not, halt nothing: call fz.gate.clearFailure() and set a new Finalize field that marks the pre-verify dropped. In gateAndFix (finalize.go:1142), return nil for that case before `passed := gateReason == ""`, so gate.clean, judgeFixerChange and runFixer do not run. In preVerify (finalize_preverify.go:56-71), clear the field with preVerifyOvertaken, and on it return (nil, false) without setting fz.preVerified. The run then waits for the lock unverified, and the holder's batch or its own locked gate judges it. Log the dropped pre-verify with the gate's log path. Add a row to TestFinalize_GateAndFixer for a lock-free pre-verify whose gate log holds only the refusal envelope. It asserts no halt, no fixer session and no pre-verify pass kept. Unverified: whether newFinalizeGateFixture can stand up another lock holder so preVerify runs; if it cannot, put the row in the pre-verify test that already scripts a holder.
- `F13` (BLOCKING): After chainGateReruns reruns, the leader halts. Its loop process ends (looplock.go's selfLockOwner names the loop process as the entry's owner). The next lock holder's takeBatch (finalize_batch.go:129) then skips the held entry because its owner is not Live. That holder gates a new chain without the halted run and lands ahead of it once the farm takes runs again. The resumed run must then merge and gate again. So the batch and its gate mark are not kept across an outage longer than the bounded waits, which Goal points 1 and 2 ask for. Several claims say each run keeps its place: summary.md:46 (the bound costs no run its place), summary.md:22, doc.go:124-125, the finalize_batchgate.go header and noFailingRunReason. They hold only for the join time. Fix: Two choices for the run's parent. (a) Build the Goal's way: in the rerun loop at finalize_batch.go:458, drop the chainGateReruns cap for batchGateNoFailingRun. Keep gating the same chain under the batch's gate mark, waiting chainGateRerunWait (with a backoff) through fz.deps.Gather.Sleep before each call, until a call judges code or ctx ends. Do the same for a lone gate under the lock in gateStop (finalize_batchgate.go:102). This holds the parent lock through the outage, which the summary's design decision chose to avoid. (b) Accept the bound and keep the code. The fixer then rewords the place claims to say that a halted run keeps its join time, but that a live lock holder may land ahead of it while it is halted. Those claims are _lym/landing/summary.md:22-23 and :46, internal/landingshed/doc.go:124-125, the finalize_batchgate.go header line 3, the noFailingRunReason text (each keeps its place in the landing queue) and landingqueue/doc.go (and so its place).

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add landing-batch-keeps-place --by parent`.
Record every other call on the run with `lym loom decision rule landing-batch-keeps-place --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept landing-batch-keeps-place` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept landing-batch-keeps-place` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/landing-batch-keeps-place`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
