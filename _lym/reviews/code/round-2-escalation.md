---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `testtiming-redundancy-capped` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (LOW): Goal item 2 asks that the cap hold on any machine, a farm host included; on a Linux host whose user manager cannot cap a scope the cap is an 8 GiB RLIMIT_DATA on each process, which bounds neither the measurement's tree nor its swap use and kills nothing Fix: Held by the run's parent; no listed added entry settles it, so it is carried. The arbiter's ruling arbiter-r1-602679 chose option (a) and its premise holds in the code: internal/proc/memorycap_linux.go#runMemoryCapped calls runDataLimited when the probe finds no scope, and runDataLimited sets RLIMIT_DATA on the started process alone. The two choices stay: (a) accept the per-process data-segment limit as Goal item 2's cap on a scopeless Linux host, as the ruling does, with the code and the wording in cmd/testtiming/main.go and redundancyRunMemory's comment left as they are; or (b) build a tree-wide cap for a scopeless host in internal/proc, which has none today. No change to the target is needed under (a).

### BLOCKING findings of the round's review

none

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add testtiming-redundancy-capped --by parent`.
Record every other call on the run with `lym loom decision rule testtiming-redundancy-capped --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept testtiming-redundancy-capped` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept testtiming-redundancy-capped` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
