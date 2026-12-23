---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-faults-are-infra-faults` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F8` (LOW): The rule `lym gate timed-host-rule` prints still sends a whole timing comparison to `--host local` when the farm cannot run one side, which the operator rule in the Goal forbids as a way forward. Fix: The author must choose. Either replace the sentence `When the farm cannot run one side of a comparison, the whole comparison, its earlier calls included, runs again with --host local.` and the two lines that define it with a report to the parent, and align the earlier line that allows `--host local`; or record that comparisons of measured times lie outside the operator rule and leave the spec as it is. In the second case, narrow the change description's bullet `No way forward of a farm failure names --host local any more.` to the gate's own messages.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A pinned junit tier whose build or collection fails, so that it writes no JUnit file, is closed as a farm fault although the tree is broken; no fixer runs and every resume halts again. Fix: Keep the one rerun, but do not count its end as a farm fault when the farm's command itself failed without a results file. In internal/gatecli/farmattempt.go, in the `farmcore.EndNoResultsFile` case, note whether `result.ExitCode != 0`, and set that on the tierResult `noVerdictResult` returns, in a new bool field of `tierResult` (internal/gatecli/tierrun.go) such as `failedWithoutResults`, documented as: the farm's command failed and sent back no whole results file. In `faultedOnFarm` return false for a result with that field set, so `unjudgedRuns.add` counts it as judged, as a run on this machine is (`junitCounter.readInvocation` keeps a non-zero exit when the file is missing). A missing file beside exit 0 stays a farm fault. Correct the doc comment of `faultedOnFarm`, and in docs/gate-farm.md the paragraph that opens `A run the farm gave no verdict, in its attempt and its one rerun, is a farm fault`, to name the exception. Cover it with a tier0 case for `faultedOnFarm`: no verdict with the field set is no fault, and no verdict without it is one.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add farm-faults-are-infra-faults --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule farm-faults-are-infra-faults --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue farm-faults-are-infra-faults --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-faults-are-infra-faults` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-faults-are-infra-faults` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-faults-are-infra-faults` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
