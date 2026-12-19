---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `fixture-pair-add-followup-603b7a` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F2` (LOW): The Added after Discussion entry orders a count of the code-side git processes of the first Add, but the summary reports 31 for the add with the two pushes and gives the first Add, which makes no push, as 19; whether that substitution meets the entry's measurement order is the parent's call. Fix: Leave the code and the summary's figures in place and defer this finding to the run's parent, who rules whether the 31-process count of the pushing add, against the reused 37, satisfies the entry's order to count the first Add.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The opening guard admits the all-zero sha, which UpdateRemoteBranchLeasedUnderHeldLocks's validSHA check lets through; git update-ref given that value deletes the tracking ref, but the in-process path writes forty zeros into the loose ref and logs a move to the null object, so it writes bytes git would not, against PATTERN-gitrepo-client-boundary. Fix: In internal/gitrepo/trackingwrites.go, updateTrackingRefInProcess's opening guard, add `|| sha == zeroSHA1` to the conditions that return `false, nil`, so a null new value falls back to the existing `git update-ref -m` call in moveTrackingRef (internal/gitrepo/pushdestination.go), which deletes the ref as git always did. zeroSHA1 is the unexported constant declared in the same file. No other change is needed; the guard's doc comment already says written is false wherever git could write otherwise.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add fixture-pair-add-followup-603b7a --by parent`.
Record every other call on the run with `lym loom decision rule fixture-pair-add-followup-603b7a --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept fixture-pair-add-followup-603b7a` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept fixture-pair-add-followup-603b7a` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
