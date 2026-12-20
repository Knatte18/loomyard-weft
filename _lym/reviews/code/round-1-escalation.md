---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `heddle-launch-lacks-file-entries` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F2` (MEDIUM): The lock-free read can keep a whole but intermediate store. A Bolt pull's replay resets the checkout onto upstream and only then re-applies the local commits, all under the board write lock. In between, heddle.json is origin's file: whole, but missing local entries. heddle.yaml rewritten mid-read falls back to the template's lym_override false, so the override layer drops with whole still true. read's doc claim that such a read saw the old store or the new is false. Fix: Two choices for the parent. (a) Accept the window: rewrite `read`'s doc comment in internal/heddleengine/render.go to say a whole read can also see a Bolt pull's mid-replay checkout, origin's store before the local commits are re-applied, and drop the claim that it saw the old store or the new. (b) Build what is missing: a short lock that every rewrite of the Bolt working tree (fabricengine's replay pick, by-entry apply and restore, plus heddle's saves) holds, and that `read` takes in place of the board write lock. That reaches into internal/fabricengine and its PATTERN-fabric-boundary rules, beyond this diff's files.
- `F3` (MEDIUM): The goal's first point is to find what holds the Bolt checkout lock for that long. The diff does nothing toward it: the refusal still names only the wait, and the change description declines the point with no Added after Discussion entry recording the drop. Fix: Two choices for the parent. (a) Accept the gap with a ruling, on the grounds that the lock-free read makes the holder matter only on the fallback path. (b) Build it: name the lock's holder in the `stayed locked` refusal of `Renderer.read`. Unverified: whether internal/lock records a holder's pid or command in the lock file. I did not read it, so (b) may first need that package to record one.

### BLOCKING findings of the round's review

none

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add heddle-launch-lacks-file-entries --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule heddle-launch-lacks-file-entries --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue heddle-launch-lacks-file-entries --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept heddle-launch-lacks-file-entries` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/heddle-launch-lacks-file-entries/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/heddle-launch-lacks-file-entries/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/heddle-launch-lacks-file-entries/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/heddle-launch-lacks-file-entries/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/heddle-launch-lacks-file-entries`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/heddle-launch-lacks-file-entries`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept heddle-launch-lacks-file-entries` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue heddle-launch-lacks-file-entries` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/heddle-launch-lacks-file-entries`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
