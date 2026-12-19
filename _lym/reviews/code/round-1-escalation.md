---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `dobby-reexec-hold-bound` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (MEDIUM): A further deploy or one failed stat during a hold zeroes reexecHeldSince, so passes run for one tick and then a fresh five-minute hold starts, which breaks the 'at most' bound doc.go and the change description state. Fix: Choose one. (a) The bound runs once per process, from the first replaced reading until the re-exec: in holdsPassesForReexec zero reexecHeldSince only when Deps.BinaryReplaced is nil or reexecFailed is set, and on a false BinaryReplaced reading return false without zeroing it, so a further deploy or a failed stat neither restarts nor reopens the window. The cost is that a binary reverted to its start identity leaves the bound spent, so a later deploy in the same process gets no hold and its re-exec waits for a moment with no pass in flight. (b) Keep the bound per deploy: reword doc.go:50 (drop 'for a fixed bound at most' for 'for a fixed bound after each further deploy'), the reexecHoldBound and holdsPassesForReexec doc comments (reexechold.go:10-12 and 16-17) and the change description's 'The hold now lasts five minutes at most' to say each deploy that lands while a hold stands restarts the bound. Under either choice, add a row to the new passes_test.go subtest where BinaryReplaced returns false for one tick at minute four and true again, and assert the pass count the chosen rule gives.
- `F2` (MEDIUM): The Idea asks to measure the hold from the dobby's log over a day of landings before bounding it; the run estimated it from one morning's landing times, since the log had no line for a hold's start. Fix: Leave the code in place and defer this to the run's parent, with two choices: accept the morning's estimates as the measurement the Idea asks for, or keep the bound and file a board note to measure the holds over a day from the new log lines once this lands and retune reexecHoldBound from that measurement. Whichever is chosen, add one sentence to the summary's '## Why five minutes' section saying the figures cover one morning, not a day.

### BLOCKING findings of the round's review

none

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add dobby-reexec-hold-bound --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule dobby-reexec-hold-bound --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue dobby-reexec-hold-bound --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept dobby-reexec-hold-bound` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/dobby-reexec-hold-bound/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/dobby-reexec-hold-bound/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/dobby-reexec-hold-bound/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/dobby-reexec-hold-bound/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/dobby-reexec-hold-bound`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/dobby-reexec-hold-bound`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept dobby-reexec-hold-bound` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue dobby-reexec-hold-bound` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/dobby-reexec-hold-bound`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
