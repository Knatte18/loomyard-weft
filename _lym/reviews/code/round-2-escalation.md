---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `batten-fabric-test-restructure` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F9` (BLOCKING): The measured after figures (fabriccli 4,720, battencli 9,300) come from the 17:27 run on tree 9c7c8085e, but commit 4efe57576 (17:48) later changed what the tests run. It restored the `remove` verb run in PushAndUnwireATaskPair, which adds fabriccli git processes, and it moved the dobby readings test onto a template copy. So the study outcome, its index entry in docs/research/README.md:9 and _lym/landing/summary.md:47-52 ("the after run on this change's final tree") quote a figure the change made obsolete, against the record entry 'After run moves to the final tree'. Fix: Settle this with the run's parent, because the record's entry 'After run moves to the final tree' allows no further after runs, so the fixer cannot re-measure alone. The figure is the tier2 git_calls of internal/fabriccli and internal/battencli from `lym gate test --tier 2 --no-carry ./internal/battencli ./internal/fabriccli` (no --host), taken on the current HEAD (07b825d21 or later), which is the final tree. The target needs it because fabriccli's measured fall of 321 must stay at least 250 on the tree that lands. Choice 1: the parent allows one more after run on the final tree, and the fixer replaces 4,720 / 9,300 and the fall in docs/research/test-git-call-sources.md:17-18, docs/research/README.md:9 and _lym/landing/summary.md:49-58 with its figures. Choice 2: the parent accepts the 9c7c8085e figures, and the fixer rewords those three places to say the after run was on 9c7c8085e, before the restored `remove` run in PushAndUnwireATaskPair and the dobby readings test's template copy, which no run measured. Unverified: how many git processes the restored `remove` adds. I did not run it.

### BLOCKING findings of the round's review

- `F9` (BLOCKING): The measured after figures (fabriccli 4,720, battencli 9,300) come from the 17:27 run on tree 9c7c8085e, but commit 4efe57576 (17:48) later changed what the tests run. It restored the `remove` verb run in PushAndUnwireATaskPair, which adds fabriccli git processes, and it moved the dobby readings test onto a template copy. So the study outcome, its index entry in docs/research/README.md:9 and _lym/landing/summary.md:47-52 ("the after run on this change's final tree") quote a figure the change made obsolete, against the record entry 'After run moves to the final tree'. Fix: Settle this with the run's parent, because the record's entry 'After run moves to the final tree' allows no further after runs, so the fixer cannot re-measure alone. The figure is the tier2 git_calls of internal/fabriccli and internal/battencli from `lym gate test --tier 2 --no-carry ./internal/battencli ./internal/fabriccli` (no --host), taken on the current HEAD (07b825d21 or later), which is the final tree. The target needs it because fabriccli's measured fall of 321 must stay at least 250 on the tree that lands. Choice 1: the parent allows one more after run on the final tree, and the fixer replaces 4,720 / 9,300 and the fall in docs/research/test-git-call-sources.md:17-18, docs/research/README.md:9 and _lym/landing/summary.md:49-58 with its figures. Choice 2: the parent accepts the 9c7c8085e figures, and the fixer rewords those three places to say the after run was on 9c7c8085e, before the restored `remove` run in PushAndUnwireATaskPair and the dobby readings test's template copy, which no run measured. Unverified: how many git processes the restored `remove` adds. I did not run it.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add batten-fabric-test-restructure --by parent`.
Record every other call on the run with `lym loom decision rule batten-fabric-test-restructure --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept batten-fabric-test-restructure` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/batten-fabric-test-restructure/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/batten-fabric-test-restructure/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/batten-fabric-test-restructure/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/batten-fabric-test-restructure/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/batten-fabric-test-restructure`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/batten-fabric-test-restructure`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept batten-fabric-test-restructure` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/batten-fabric-test-restructure`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
