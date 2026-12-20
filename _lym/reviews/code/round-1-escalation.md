---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `dobby-pass-wave-c21aa2-decisions` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (MEDIUM): A hosted pusher that stalls while holding its lock is never recovered short of a dobby restart, nothing prompts that restart, and no goroutine stacks of it are kept, where a stalled pusher process was ended and its stacks kept after an hour. Fix: Two choices for the parent. (a) Accept the gap: make the owed entry's reason name the way forward for a hosted holder, for example a reason constant beside reasonHolderNotEnded in internal/runpusher/run.go that says the stalled pusher runs inside the dobby and a restart of the dobby frees the lock, written by noteTakeoverFailed when endHolder refused an in_process holder, and add the stall-until-restart behaviour to the change description's Design decisions. (b) Build in-host recovery: have HostInProcess keep a per-target context.CancelFunc and a stack dump hook, and have endHolder, when the in_process record names this same process, write runtime.Stack(all goroutines) to stalledStderrPath(t) and cancel that target's context before trying the lock again; a takeover from another process still refuses. Unverified: that every blocking call on the pusher's path honours ctx cancellation, so (b) frees the lock only for waits that do.
- `F4` (LOW): HostPushersInProcess sets the push round window for the whole dobby, so every push round the dobby opens, a pass's landing push under the parent lock included, now waits the window; the Goal does not ask for it, and the verb's comment "The window is process-wide, so only a process that serves this pusher alone sets it" no longer holds. Fix: Two choices for the parent. (a) Accept the process-wide window: then reword the pusherCmd RunE comment above gitrepo.SetPushRoundWindow so it no longer says only a process serving this pusher alone sets it, for example that the window is process-wide and set by a process whose pushes are its pushers' or that hosts them. (b) Confine the window to the hosted pushers' rounds, by carrying it on the network context pusherNetworkContext builds and reading it in gitrepo's round, which needs a context-carried window gitrepo does not have today.

### BLOCKING findings of the round's review

none

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add dobby-pass-wave-c21aa2-decisions --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule dobby-pass-wave-c21aa2-decisions --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue dobby-pass-wave-c21aa2-decisions --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept dobby-pass-wave-c21aa2-decisions` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept dobby-pass-wave-c21aa2-decisions` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue dobby-pass-wave-c21aa2-decisions` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
